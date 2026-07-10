---
name: instagram-platform
description: Guide for building apps against Meta's Instagram Platform - authentication (Business Login for Instagram or Facebook Login for Business), content publishing, comment moderation, messaging, webhooks, sharing to Stories/Feed, and oEmbed. Use when a user wants to build, debug, or extend an app that reads or writes Instagram professional (business/creator) account data via the Graph API.
---

# Instagram Platform (Meta) App Builder

## Overview

The Instagram Platform is Meta's set of APIs for apps that act on behalf of **Instagram professional accounts** (Business or Creator). It is not a general Instagram scraping or consumer-account API — every capability requires the account owner to grant permissions through a login flow, and most endpoints are rate-limited per-account.

Use this skill when a user wants to:
- Publish photos, videos, Reels, or carousels to Instagram on behalf of a user
- Read/reply to comments, or detect @mentions
- Send/receive Instagram DMs from an app (support bots, automated replies)
- Set up webhooks for real-time notifications (comments, mentions, messages, story expiry)
- Let app users share content to their own Instagram Stories/Feed from a mobile app
- Embed public Instagram posts on a website
- Pick between the two API configurations and design the OAuth flow

## Step 0: Pick the right API configuration

There are two mutually exclusive configurations. Decide this first — it determines the base URL, token type, and which permissions/features exist.

| | **Business Login for Instagram** | **Facebook Login for Business** |
|---|---|---|
| App users log in with | Instagram credentials | Facebook credentials |
| Requires a linked Facebook Page | No | Yes |
| Access token type | Instagram User access token | Facebook User/Page access token |
| Base URL | `graph.instagram.com` | `graph.facebook.com` |
| Hashtag search, Product tagging, Partnership Ads | No | Yes |
| Messaging | Native Instagram Messaging | Via Messenger Platform |

Load `reference/overview.md` for the full comparison table, permission list, access levels (Standard vs Advanced), and rate-limit formula before starting implementation — nearly every downstream decision (which permissions to request, which base URL, whether App Review is needed) depends on details there.

## Step 1: Register the app and configure login

1. Register as a Meta developer and create an app in the [Meta App Dashboard](https://developers.facebook.com/apps).
2. Add the product matching Step 0's choice (Instagram > API setup with Instagram login, or Facebook Login for Business + Messenger + Instagram > API setup with Facebook login).
3. Configure the embed URL / OAuth redirect URIs in the dashboard.
4. Implement the OAuth flow. Load `reference/authentication.md` for the full, verified request/response cycle (embed URL params, code exchange, short-lived → long-lived token exchange, refresh) — get this exactly right, since access tokens gate every other endpoint.

Standard Access (default) only works for accounts the app owner manages. Advanced Access — required to serve third-party accounts — needs App Review and Business Verification (see `reference/overview.md`).

## Step 2: Implement the core feature(s) the user actually needs

Don't implement every capability speculatively — build only what's asked for.

- **Publishing media / carousels / Reels** → `reference/publishing-and-comments.md`
- **Comment moderation, @mentions** → `reference/publishing-and-comments.md`
- **Sending/receiving DMs, private replies, human agent tag** → `reference/messaging.md`
- **Real-time notifications** (comments, mentions, messages, story expiry) → `reference/webhooks.md` — implement this if the app needs anything time-sensitive; it's strongly preferred over polling and is required for messaging.
- **Letting the app's own users share content out to their Instagram Stories/Feed** (different from the Graph API — this is a mobile intent/URL-scheme integration, no access token needed) → `reference/sharing.md`
- **Embedding a public post on a website** → `reference/embedding.md` (also no access token needed)

## Step 3: Webhooks (if the app needs real-time events)

Webhooks require a publicly reachable HTTPS endpoint with a valid (non-self-signed) TLS cert. Load `reference/webhooks.md` for the verification-request/event-notification contract, payload signature validation, the field↔permission table, and rate/retry behavior. Get the endpoint working and verified in the dashboard *before* trying to subscribe an account — subscription will silently fail otherwise.

## Step 4: Before shipping

- Confirm the app is set to **Live** in the App Dashboard (required for webhooks to fire and generally for any non-owner account).
- If serving third-party accounts, confirm App Review + Business Verification are complete for every permission actually used — request the minimum permission set needed.
- Add disclosure text for any automated messaging experience (legally required in some jurisdictions, e.g. California, Germany — see `reference/messaging.md`).
- Respect rate limits: `4800 * impressions-in-last-24h` for standard Graph calls; separate fixed limits for messaging endpoints (see `reference/messaging.md`).

## Fetching current details

Meta's docs change frequently (scope names, version numbers, endpoint paths). The reference files here capture the durable architecture and were verified against `developers.facebook.com/documentation/instagram-platform/` — but before shipping, WebFetch the specific page for the endpoint you're implementing to confirm current field names, permission names, and API version (`v25.0` etc. at time of writing).
