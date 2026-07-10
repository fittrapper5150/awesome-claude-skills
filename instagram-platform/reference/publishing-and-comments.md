# Content Publishing & Comment Moderation

## Content publishing

Publish single images, videos, Reels (single-media posts), or carousels (multiple images/videos) on behalf of an app user's Instagram professional account.

Available on both login configurations. On Facebook Login for Business, Stories publishing is **business-account only** (not available to Creator accounts); on Instagram Login, publishing generally covers photos, videos, and Stories per the account type's normal capabilities.

The publish flow for the Graph API is a two-step **container → publish** pattern (this is the stable, well-documented shape of the Content Publishing API — confirm current field names against the live reference before shipping, since parameter names shift between API versions):

1. `POST /<IG_ACCOUNT_ID>/media` with `image_url` (or `video_url`, or `media_type=CAROUSEL` + `children`) to create a media container. Returns a container ID.
2. Poll `GET /<CONTAINER_ID>?fields=status_code` until `status_code` is `FINISHED` (video/Reel processing is asynchronous; images are usually near-instant).
3. `POST /<IG_ACCOUNT_ID>/media_publish` with `creation_id=<CONTAINER_ID>` to publish.

Content Delivery Network (CDN) URLs returned for published media are privacy-aware: they stop resolving once the content is deleted or (for Stories) expires. Don't cache them as permanent URLs.

Fetch `developers.facebook.com/documentation/instagram-platform/content-publishing` directly before implementing — this is one of the most frequently updated endpoints (carousel limits, Reels-specific fields, publishing rate limits per day).

## Comment moderation

Operations available on media the app user's account owns:
- Get comments (and replies)
- Reply to a comment
- Delete a comment
- Hide / unhide a comment
- Enable / disable commenting on a media object

Also used to detect **@mentions**: media where the account has been tagged by another Instagram user's comment or caption.

Required permission: `instagram_business_manage_comments` (Instagram Login) or `instagram_manage_comments` (Facebook Login).

Notes:
- Album (carousel) IDs are not included in webhook comment notifications — resolve the parent album via the Comment ID if needed.
- Live media comments only generate notifications during the live broadcast itself.
- Comment moderation combined with the `comments`/`live_comments`/`mentions` webhook fields (see `webhooks.md`) lets you build a moderation queue without polling.

## Collaborators (Facebook Login for Business only)

Co-authored ("collaborator") posts: only the publishing account's API credentials can access data about the post. Collaborators cannot query it via the API, except when it surfaces in top-performing/recently-published hashtagged-media searches.
