# Authentication

Two distinct OAuth-style flows depending on the API configuration chosen in Step 0. Do not mix them.

## Business Login for Instagram

Source: developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/business-login

### Endpoints
- `https://www.instagram.com/oauth/authorize` — get an authorization code from the app user
- `https://api.instagram.com/oauth/access_token` — exchange code for a short-lived access token
- `https://graph.instagram.com/access_token` — exchange short-lived for long-lived token
- `https://graph.instagram.com/refresh_access_token` — refresh a long-lived token

### Prerequisites (App Dashboard)
Under **Instagram > API setup with Instagram login > 3. Set up Instagram business login > Business login settings**, collect:
- Instagram App ID
- Instagram App Secret
- Registered OAuth redirect URI(s)

### Step 1 — Get authorization

Embed URL (paste in an anchor/button on your site):

```
https://www.instagram.com/oauth/authorize
  ?client_id=990602627938098
  &redirect_uri=https://my.m.redirect.net/
  &response_type=code
  &scope=instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments,instagram_business_content_publish
```

Query params:
| Param | Required | Notes |
|---|---|---|
| `client_id` | yes | Instagram App ID |
| `redirect_uri` | yes | Must exactly match a registered URI (watch for trailing slashes) |
| `response_type` | yes | always `code` |
| `scope` | yes | comma- or space-URL-encoded list of permissions |
| `enable_fb_login` | no | `true` (default) shows Facebook Login option on the IG login page; `false` hides it |
| `force_reauth` | no | `true` forces credential re-entry even if already logged into Instagram |
| `state` | no | opaque value round-tripped back to you; use for CSRF protection |

On success, redirect includes `?code=...` (valid 1 hour, single use — strip any trailing `#_`). On cancellation, redirect includes `error=access_denied&error_reason=user_denied&error_description=...` — handle this gracefully in the UI.

### Step 2 — Exchange code for short-lived token

```bash
curl -X POST https://api.instagram.com/oauth/access_token \
  -F 'client_id=990602627938098' \
  -F 'client_secret=a1b2C3D4' \
  -F 'grant_type=authorization_code' \
  -F 'redirect_uri=https://my.m.redirect.net/' \
  -F 'code=AQBx-hBsH3...'
```

Response:
```json
{
  "data": [
    {
      "access_token": "EAACEdEose0...",
      "user_id": "1020...",
      "permissions": "instagram_business_basic,instagram_business_manage_messages,instagram_business_manage_comments,instagram_business_content_publish"
    }
  ]
}
```

### Step 3 — Exchange for a long-lived token (60 days)

**Server-side only** — this call includes the app secret; never expose it client-side.

```bash
curl -i -X GET "https://graph.instagram.com/access_token?grant_type=ig_exchange_token&client_secret=a1b2C3D4&access_token=EAACEdEose0..."
```

Response: `{"access_token": "...", "token_type": "bearer", "expires_in": 5183944}`

### Refreshing a long-lived token

Conditions: token is ≥24h old, not yet expired, and the `instagram_business_basic` permission was granted. Tokens unrefreshed for 60 days expire permanently.

```bash
curl -i -X GET "https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&access_token=EAACEdEose0..."
```

Same response shape as Step 3.

## Facebook Login for Business

App users authenticate with Facebook credentials; the app receives a Facebook User or Page access token instead of an Instagram User token. Requirements:
- The Instagram professional account must be linked to a Facebook Page.
- The app user needs an admin-equivalent task on that Page (see the tasks table in `overview.md`) to grant the corresponding permission.
- Standard OAuth dialog flow via `facebook.com/dialog/oauth` (Facebook Login for Business), exchanging for a Page access token via `GET /me/accounts` afterward.
- Base URL for all subsequent Graph calls is `graph.facebook.com`.
- Permissions use the `instagram_basic` / `instagram_content_publish` / `instagram_manage_comments` / `instagram_manage_insights` / `instagram_manage_messages` / `pages_show_list` / `pages_read_engagement` family (not the `instagram_business_*` scopes used by Instagram Login).

This flow follows the general [Facebook Login for Business](https://developers.facebook.com/documentation/facebook-login/facebook-login-for-business) pattern — fetch that page directly when implementing, since dashboard steps and exact permission requests are configured per-product there.
