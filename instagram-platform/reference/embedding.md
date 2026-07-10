# Embedding Instagram Posts (oEmbed)

Source: developers.facebook.com/documentation/instagram-platform/oembed

Embed a public Instagram photo, video, Reel, or Feed post on a website via the oEmbed endpoint. No user access token needed for the request itself, but it does require a valid app access token (`app_id|app_secret` or a generated app token) since the endpoint lives on the Graph API.

## Endpoint

Base URL: `graph.facebook.com`

```
GET /instagram_oembed?url=<URL_OF_THE_POST>
```

```bash
curl -X GET "https://graph.facebook.com/v25.0/instagram_oembed?url=https://www.instagram.com/p/fA9uwTtkSN/"
```

Response:
```json
{
  "version": "1.0",
  "provider_name": "Instagram",
  "provider_url": "https://www.instagram.com/",
  "type": "rich",
  "width": 658,
  "html": "<blockquote class=\"instagram-media\" data-instgrm-ca...>"
}
```

## Accepted URL formats

- Single image / carousel: `https://www.instagram.com/p/{media-shortcode}/`
- Video / Reel: `https://www.instagram.com/reel/{media-shortcode}/`
- Profile: `https://www.instagram.com/{username}`

## Rendering

The returned `html` references Instagram's `embed.js`. When that script loads, it scans the page and renders every `instagram-media` blockquote it finds. If you load the script yourself (e.g. bundling it, or rendering multiple embeds dynamically after initial page load), pass `omitscript=true` in the oEmbed request and call `instgrm.Embeds.process()` manually after inserting new HTML into the DOM.

The embed is responsive; set a cap with the `maxwidth` query parameter if needed.

## Limits and restrictions

- 1,000 requests/hour rate limit.
- Not supported: private/inactive/age-restricted accounts, accounts with Embeds disabled in their privacy settings, Stories, Shadow DOM.
- **Usage restriction**: oEmbed data may only be used to render a front-end view of the post. Extracting, persisting, or analyzing the metadata/content (e.g. for analytics) is explicitly prohibited by Meta's terms.
