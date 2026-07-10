# Webhooks

Source: developers.facebook.com/documentation/instagram-platform (Setup Webhooks Subscriptions)

Webhooks deliver real-time notifications for comments, @mentions, story expiry, and messages — use them instead of polling.

## Steps

1. Create an endpoint on your server that handles both verification requests and event notifications.
2. In the Meta App Dashboard, subscribe the app to webhook fields.
3. Call the Graph API to enable the app user's account to receive notifications.
4. Test by triggering a real event (e.g. send the test account a message).

A [sample Node.js app](https://github.com/fbsamples/graph-api-webhooks-samples) (deployable to Heroku) is available for quick testing.

## Requirements by configuration

| | Business Login for Instagram | Facebook Login for Business | Instagram Messaging via Messenger Platform |
|---|---|---|---|
| Access level | Advanced Access | Advanced Access for `comments`/`live_comments` | Advanced Access |
| Access token | Instagram User token | Facebook User/Page token | Facebook User/Page token |
| Business Verification | Required | Required | Required |
| Base URL | `graph.instagram.com` | `graph.facebook.com` | `graph.facebook.com` |
| Endpoint representing the account | `/<IG_ACCOUNT_ID>` or `/me` | `/<PAGE_ID>` or `/me` | `/<PAGE_ID>` or `/me` |
| Basic permission | `instagram_business_basic` | `instagram_basic` | `instagram_basic` |

## Limitations

- App must be set to **Live** in the App Dashboard to receive any webhook notifications.
- The IG professional account that owns the media must be **public** to get comment/@mention notifications.
- Live media comment notifications only fire during the live broadcast.
- No per-field webhook customization per account — subscribing to a field delivers all events for that field, for every field the app is subscribed to.
- Album IDs are not included in notifications — resolve via the Comment ID.
- `story_insights` notifications only cover the first 24h before a story expires (even if it becomes a Highlight).

## Create the endpoint

Must be HTTPS with a valid (non-self-signed) TLS cert. Handle two request types:

### Verification requests

Sent as a `GET` whenever you configure Webhooks in the dashboard:

```
GET https://your-domain.com/webhooks?hub.mode=subscribe&hub.challenge=1158201444&hub.verify_token=meatyhamhock
```

Your endpoint must:
1. Check `hub.verify_token` matches the Verify Token you set in the dashboard.
2. Respond with the raw `hub.challenge` value (as `int`).

Note: PHP converts `.` to `_` in query param names (`hub_mode`, not `hub.mode`).

### Event notifications

Sent as `POST` with a JSON body when a subscribed field changes, signed with SHA256 in `X-Hub-Signature-256: sha256={signature}`.

```json
{
  "entry": [
    {
      "time": 1520383571,
      "changes": [
        {"field": "photos", "value": {"verb": "update", "object_id": "10211885744794461"}}
      ],
      "id": "10210299214172187",
      "uid": "10210299214172187"
    }
  ],
  "object": "user"
}
```

Common payload properties: `object` (type), `entry` (array of changes, may batch multiple objects of the same type), `id`, `changed_fields` (names only, if "Include Values" is disabled) or `changes` (full new values, if enabled), `time` (UNIX timestamp of notification send, not the underlying event).

**Validate the payload**: recompute a SHA256 HMAC over the raw body using your App Secret and compare to the `X-Hub-Signature-256` header. Don't skip this — it's your only proof the request came from Meta.

**Respond `200 OK`** to every notification. Historical payloads are not queryable later — persist anything you need to keep.

**Frequency**: batches of up to 1000 updates (not guaranteed — handle each webhook independently). Failed deliveries retry immediately, then with decreasing frequency for up to 36 hours, after which they're dropped. Your server must dedupe.

## Enable subscriptions (per account)

```bash
curl -i -X POST \
  "https://graph.instagram.com/v25.0/<IG_ACCOUNT_ID>/subscribed_apps?subscribed_fields=comments,messages&access_token=EAAFB..."
```
`/me` also works in place of the explicit ID. Response: `{"success": true}`.

## Subscribable fields → required permissions

| Field | Instagram Login permissions | Facebook Login permissions | Messenger Platform permissions |
|---|---|---|---|
| `comments` | `instagram_business_basic`, `instagram_business_manage_comments` | `instagram_basic`, `instagram_manage_comments`, `pages_manage_metadata`, `pages_read_engagement`, `pages_show_list` | — |
| `live_comments` | same as `comments` | same as `comments` | — |
| `mentions` | included in `comments` notification | same as `comments` | — |
| `message_echoes` | `instagram_business_basic`, `instagram_business_manage_comments` | — | included in `messages` |
| `message_reactions` | `instagram_business_basic`, `instagram_business_manage_messages` | — | `instagram_basic`, `instagram_manage_messages`, `pages_manage_metadata`, `pages_read_engagement`, `pages_show_list` |
| `messages` | `instagram_business_basic`, `instagram_business_manage_messages` | — | same as `message_reactions` |
| `messaging_handover` | same as `messages` | — | same as `message_reactions` |
| `messaging_optins` | same as `messages` | — | — |
| `messaging_policy_enforcement` | — | — | same as `message_reactions` |
| `messaging_postbacks` | same as `messages` | — | same as `message_reactions` |
| `messaging_referral` | same as `messages` | — | same as `message_reactions` |
| `messaging_seen` | same as `messages` | — | same as `message_reactions` |
| `response_feedback` | — | — | same as `message_reactions` |
| `standby` | same as `messages` | — | same as `message_reactions` |
| `story_insights` | — | `instagram_basic`, `instagram_manage_insights`, `pages_manage_metadata`, `pages_read_engagement`, `pages_show_list` | — |

## mTLS (optional, hardened setups)

Meta can present a client certificate (signed by a Meta-owned CA, currently `meta-outbound-api-ca-2025-12.pem`) during the TLS handshake so your server can verify requests genuinely originate from Meta's outbound infrastructure, in addition to signature validation. Configure your server/load balancer to trust that CA and verify the common name `client.webhooks.fbclientcerts.com`. This is additive to, not a replacement for, `X-Hub-Signature-256` validation.

## Testing

Under the Webhooks product in the dashboard, use the **Test** button on a field to send a sample payload ("Send to My Server"). For end-to-end testing, message the test IG professional account and confirm a `messages` event arrives with `is_echo`/`is_self` set appropriately.
