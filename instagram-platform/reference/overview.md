# Instagram Platform Overview

Source: developers.facebook.com/documentation/instagram-platform/overview and instagram-api-with-instagram-login

The Instagram Platform is a collection of APIs for apps that access data for Instagram professional accounts (businesses and creators). Your app either serves only your own Instagram professional account, or serves other professional accounts you don't own/manage.

## The two API configurations

### Instagram API with Business Login for Instagram
- App users log in with **Instagram credentials**.
- Does **not** require a linked Facebook Page.
- Access token type: **Instagram User access token**.
- Base URL: `graph.instagram.com`.
- Capabilities: comment moderation, content publishing, media insights, mentions, native Instagram messaging.
- Cannot access ads or product tagging.
- New scope values (replacing `business_basic`, `business_content_publish`, `business_manage_comments`, `business_manage_messages`):
  - `instagram_business_basic`
  - `instagram_business_content_publish`
  - `instagram_business_manage_messages`
  - `instagram_business_manage_comments`

### Instagram API with Facebook Login for Business
- App users log in with **Facebook credentials**.
- **Requires** the Instagram professional account to be linked to a Facebook Page, and the app user must be able to perform admin-equivalent tasks on that Page.
- Access token type: **Facebook User or Page access token**.
- Base URL: `graph.facebook.com`.
- Additional capabilities not available on Instagram Login: hashtag search, product tagging, partnership ads, business discovery (basic metadata/metrics on *other* Instagram businesses/creators).
- Messaging goes through the Messenger Platform's Instagram Messaging API, not native.
- Cannot access Instagram consumer (non-professional) accounts.
- Content Publishing is available to all professional accounts except Stories, which is business-only.
- No result ordering; only User Insights supports time-based pagination (all endpoints support cursor pagination).

## Access levels

- **Standard Access** (default): app can only act on Instagram professional accounts that have a role on the app itself (i.e., accounts the developer manages/added for testing). No App Review needed.
- **Advanced Access**: required if the app serves accounts it doesn't own/manage, or users without a role on the app/business. Requires **App Review** and **Business Verification**.

## App Review

Meta App Review verifies approved use of permissions before granting Advanced Access. Private apps (no UI, intranet-only, or no Facebook Login for Business) can request only `instagram_basic` and `instagram_manage_comments` without a public reviewable UI.

## Base URLs
- Business Login for Instagram → `graph.instagram.com`
- Facebook Login for Business → `graph.facebook.com`

## Facebook Page tasks (Facebook Login for Business only)

The app user must be able to perform these tasks on the linked Page to grant the corresponding permission:

| Task (UI name) | Task (API name) | Grantable permissions |
|---|---|---|
| Ads | `PROFILE_PLUS_ADVERTISE` | `instagram_basic` |
| Content | `PROFILE_PLUS_CREATE_CONTENT` | `instagram_basic`, `instagram_content_publish` |
| Full control | `PROFILE_PLUS_FULL_CONTROL` | `instagram_basic`, `instagram_content_publish` |
| Insights | `PROFILE_PLUS_ANALYZE` | `instagram_basic`, `instagram_manage_insights` |
| Messages | `PROFILE_PLUS_MESSAGING` | `instagram_basic`, `instagram_manage_messages` |
| Community Activity | `PROFILE_PLUS_MODERATE` | `instagram_basic`, `instagram_manage_comments` |

Tasks are returned by `GET /me/accounts`.

## Scoped user IDs

- **Instagram-scoped User ID**: created when an Instagram user comments/messages/interacts with a professional account; specific to (person, IG account) pair.
- **Page-scoped User ID**: same concept but keyed to the linked Facebook Page.

## `/me` endpoint

`/me` translates to the object ID of whichever account/Page the current access token belongs to; can also represent IDs, comments, conversations, media, posts, reels, stories owned by that account.

## Rate limiting

All endpoints (except Business Discovery and Hashtag Search, which use Platform Rate Limiting) are subject to Instagram Business Use Case rate limiting:

```
Calls allowed per 24h = 4800 * (number of impressions on the app user's content in the last 24h)
```

Call count is unique per (app, app user) pair, rolling 24h window.

### Messaging-specific rate limits
- Conversations API: 2 calls/sec per IG professional account
- Private Replies API: 100 calls/sec per account (Live comments); 750 calls/hour per account (post/reel comments)
- Send API: 100 calls/sec per account for text/links/reactions/stickers; 10 calls/sec for audio/video

## Business Verification

Required whenever Advanced Access is required (app used by people without a role on the app or on a Business that claimed the app).

## Comment moderation

Get, reply, delete, hide/unhide, enable/disable comments on media the app user owns. Also detects @mentions of the account by other Instagram users. CDN URLs returned for media are privacy-aware (return nothing once content is deleted/expired).

## Collaborators (Facebook Login for Business only)

Instagram Collaborator Tags let multiple accounts co-author a post. With few exceptions, only the publishing account can access API data about co-authored media — collaborators cannot, except when searching top-performing/recent hashtagged media.

## Developing with Meta

| | Business Login for Instagram | Facebook Login for Business |
|---|---|---|
| Products required | Instagram > API setup with Instagram login | Facebook Login for Business + Messenger (with Instagram settings) + Instagram > API setup with Facebook login |
| App ID used | Instagram App ID (Instagram > API setup with Instagram login dashboard section) | Meta App ID (top of App Dashboard) |

## Webhooks

Strongly recommended over polling — see `webhooks.md` for the full contract. Reduces call volume and rate-limit risk.
