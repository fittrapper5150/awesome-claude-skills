# Messaging

An Instagram user messages an app user's professional account; the message lands in that account's Instagram inbox and a webhook fires to your server (subscribe to the `messages` field — see `webhooks.md`). Your app replies via the API.

## Which API you use depends on your login configuration

- **Business Login for Instagram** → native Instagram Messaging endpoints, base URL `graph.instagram.com`, permission `instagram_business_manage_messages`.
- **Facebook Login for Business** → [Messenger Platform's Instagram Messaging API](https://developers.facebook.com/documentation/business-messaging/instagram-messaging), base URL `graph.facebook.com`, permission `instagram_manage_messages` (+ Page permissions). Fetch that page directly for the current message-type reference (text, media, quick replies, reactions, templates) — it's maintained as part of the broader Messenger Platform docs and changes independently of the rest of the Instagram Platform docs.

## Response window and the human agent tag

- Standard reply window: **24 hours** after the user's last message.
- To extend to **7 days**, tag the response with `human_agent` — intended for cases needing genuine human follow-up (e.g. business closed for the weekend, issue needs >24h to resolve). Don't use it to work around the 24h window for bot replies.

## Automated-experience disclosure

If required by applicable law (call out **California** and **Germany** specifically as jurisdictions Meta flags), an automated chat experience must disclose it is automated:
- at the start of the conversation,
- after a significant time gap,
- when handing off from human to automated.

Example disclosures: "I'm the [Page Name] bot," "You are interacting with an automated experience." Recommended as best practice everywhere, not just where legally mandated.

## Escalation to a human

- **Single app**: build a custom inbox in the same app that also serves the automated experience.
- **Multiple apps**: use [Handover Protocol](https://developers.facebook.com/docs/messenger-platform/handover-protocol) to pass the conversation from an automated app to a human-staffed app/inbox.

## Instagram Inbox behavior

- Notifications are **off by default**; app users must enable them in Inbox Settings.
- Folders: **Primary** (new conversations from followers), **General**, **Requests** (messages from non-followers — not marked Seen until accepted).
- Replying via a third-party app/API always moves the conversation to **General**, regardless of the account's folder settings.
- Folder metadata is not exposed via webhooks or the API.

## Rate limits (see also `overview.md`)

- Conversations API: 2 calls/sec per IG professional account.
- Private Replies API: 100 calls/sec per account (Live comments); 750 calls/hour per account (post/reel comments).
- Send API: 100 calls/sec per account for text/link/reaction/sticker messages; 10 calls/sec for audio/video messages.

## Implementation checklist

1. Subscribe to the `messages` webhook field (and `message_echoes`, `message_reactions` if needed) — see `webhooks.md`.
2. Build the reply endpoint using the Send API for your chosen configuration.
3. Decide the escalation strategy (single app vs. Handover Protocol) before launch, not after.
4. Add disclosure copy to the first automated message.
5. Respect the 24h/7-day reply window; don't let queued replies silently fail past it.
