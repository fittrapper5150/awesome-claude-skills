# Sharing to Feed / Stories (mobile intent integration)

This is a **different integration surface** from the Graph API sections above: it lets a mobile app hand off content to the Instagram app so a *human user* can post it themselves. No access token, permission, or App Review is required — it's a platform-level intent/URL-scheme handoff, not an authenticated API call.

## Sharing to Feed

Source: developers.facebook.com/documentation/instagram-platform/sharing-to-feed

### Android

Use an implicit `Intent` with `ACTION_SEND` and `EXTRA_STREAM` so the OS offers Instagram as a share target:

```java
private void createInstagramIntent(String type, String mediaPath) {
    Intent share = new Intent(Intent.ACTION_SEND);
    share.setType(type); // "image/*" or "video/*"
    File media = new File(mediaPath);
    Uri uri = Uri.fromFile(media);
    share.putExtra(Intent.EXTRA_STREAM, uri);
    startActivity(Intent.createChooser(share, "Share to"));
}
```

Shareable content limits:
| Type | Formats | Constraints |
|---|---|---|
| Image | JPEG, GIF, PNG | — |
| Video | MKV, MP4 | 3s–10min, min 640×640px |

### iOS

Use **Universal Links** to open the Instagram app directly at a specific screen:

| Universal link | Action |
|---|---|
| `https://www.instagram.com` | Launch the app |
| `https://www.instagram.com/create/story` | Launch camera/photo library for story creation |
| `https://www.instagram.com/p/{media_id}` | Open a specific post |
| `https://www.instagram.com/{username}` | Open a profile |
| `https://www.instagram.com/explore/locations/{location_id}` | Open a location feed |
| `https://www.instagram.com/explore/tags/{tag_name}` | Open a hashtag page |

```objc
NSURL *instagramURL = [NSURL URLWithString:@"https://www.instagram.com/create/story"];
if ([[UIApplication sharedApplication] canOpenURL:instagramURL]) {
    [[UIApplication sharedApplication] openURL:instagramURL];
}
```

Alternatively, use the **Document Interaction API**: save the image as PNG/JPEG with a `.ig` extension (UTI `com.instagram.photo`) to trigger Instagram's sharing flow with the image preloaded in the filter screen. Use extension `.igo` (UTI `com.instagram.exclusivegram`) to show *only* Instagram in the share sheet instead of all JPEG-conforming apps. Prefer a 640×640px JPEG — larger images are resized dynamically.

## Sharing to Stories

Same underlying mechanism (implicit intents on Android, universal links/document interaction on iOS) but targeting the Stories camera/composer instead of the Feed composer — e.g. `https://www.instagram.com/create/story` on iOS. Meta's native "share to Stories" SDK integration additionally supports passing a background image/video plus an optional sticker image and background top/bottom gradient colors as intent extras, which Instagram overlays into the Stories composer.

Fetch `developers.facebook.com/documentation/instagram-platform/sharing-to-stories` directly when implementing this — confirm the current intent extra key names (they are Meta SDK constants, not stable public strings) and platform SDK version before shipping, since this page wasn't available to verify at skill-authoring time.
