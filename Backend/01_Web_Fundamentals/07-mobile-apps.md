# 1.7 — Mobile Apps

> Backend engineers ship apps for mobile clients constantly. Knowing the **four kinds of mobile apps** — native, hybrid, cross-platform, web — and how each interacts with the backend dictates API shape, auth flow, push notifications, and offline behavior. This chapter is the working backend engineer's mental model of the mobile landscape.

## The four kinds

| Type | What | Examples |
|---|---|---|
| **Native** | Written in the platform's first-class language | Swift (iOS), Kotlin (Android) |
| **Cross-platform** | One codebase compiles to native for both | React Native, Flutter, Kotlin Multiplatform |
| **Hybrid** | Web app wrapped in a native shell | Cordova, Ionic, Capacitor |
| **Web / PWA** | Pure web app installable from a browser | Twitter PWA, Starbucks PWA |

Each makes different trade-offs across **performance**, **dev cost**, **distribution**, and **hardware access**.

## Trade-off matrix

| | Native | Cross-platform (RN/Flutter) | Hybrid | PWA |
|---|---|---|---|---|
| Performance | Excellent | Very good | Mediocre | Good |
| UI fidelity | Native | Near-native (Flutter draws its own; RN uses native components) | Web-like | Web |
| Hardware access (camera, BLE, NFC) | Full | Most via plugins | Limited via plugins | Limited APIs (camera/location yes; BLE no on iOS) |
| Dev cost | High (2 teams: iOS, Android) | Medium (1 team) | Low | Lowest (you may already have a web app) |
| Hot reload | No | Yes | Yes | Yes |
| Distribution | App store | App store | App store | Browser / app store (some PWAs publishable) |
| Offline | Custom impl | Custom impl | Custom impl | Service workers (mature) |
| Push notifications | Yes | Yes (via plugins) | Yes (via plugins) | Yes (Web Push — full on Android, limited on iOS Safari 16+) |

## Native (iOS / Android)

```
iOS: Swift + UIKit / SwiftUI + Xcode + TestFlight
Android: Kotlin + Jetpack Compose + Android Studio + Play Console
```

- The default for **performance-critical apps**: games, AR/VR, low-latency UI.
- The default when you need **deep platform features**: Live Activities (iOS), Material You (Android), widget SDKs, HealthKit, ARKit.
- Cost: maintain two codebases. Two teams or one team with split focus.

**Backend impact**: your APIs serve native HTTP clients (URLSession, OkHttp). Auth often uses platform keystores (Keychain on iOS, Keystore on Android) for token storage.

## Cross-platform (React Native, Flutter)

| | React Native | Flutter |
|---|---|---|
| Language | JavaScript / TypeScript | Dart |
| Rendering | Native components via bridge | Own rendering engine (Skia) |
| UI fidelity | Native (UIKit, Material) | Pixel-identical custom widgets |
| Tooling | Metro, Expo | Flutter CLI |
| Backed by | Meta | Google |

Both compile to native. Both deliver "good enough" performance for ~95% of apps.

- **React Native**: leverage existing React skills; great for teams already on React. Expo simplifies the toolchain.
- **Flutter**: more consistent visuals across platforms; steeper learning curve (Dart, widget tree).

In 2026 these are the **defaults for new mobile apps** unless you have a specific native reason.

**Backend impact**: same as native (HTTP). Cross-platform apps often use the same API as the web client — uniform endpoint design matters.

## Hybrid (WebView + native shell)

```
HTML + CSS + JS, wrapped in a native shell that adds APIs for camera, etc.
```

- Apache Cordova was the OG; **Capacitor** (by Ionic) is the modern successor.
- Plugins expose native APIs to JavaScript.
- WebView performance is the ceiling — animations and 60fps interactions suffer.

**When it makes sense**: you have a strong web team and want a "good enough" mobile app cheaply. Or you're wrapping an existing web app to ship to app stores.

**When it doesn't**: anything performance-sensitive.

## Progressive Web Apps (PWAs)

A regular website with three extras:

1. **Web App Manifest** — JSON describing icons, name, theme color, display mode. Lets the browser offer "Install app."
2. **Service Worker** — JS that intercepts network requests; enables offline.
3. **HTTPS** — required.

Result: an icon on the home screen, full-screen launch, offline support.

```json
// manifest.json
{
  "name": "My App",
  "short_name": "App",
  "start_url": "/",
  "display": "standalone",
  "icons": [{"src": "/icon-192.png", "sizes": "192x192", "type": "image/png"}]
}
```

```js
// service worker
self.addEventListener('fetch', e => {
  e.respondWith(
    caches.match(e.request).then(r => r || fetch(e.request))
  );
});
```

- **Pros**: instant deployment (no app-store review), one codebase, shared with desktop web, very cheap.
- **Cons**: limited hardware access (no BLE on iOS, no NFC, no background sync on iOS), no in-app purchases via app store SDKs (you'd use Stripe etc.), Apple historically lukewarm support.

iOS Safari supports PWAs since 11.3 but with deliberate restrictions (Apple wants you in the App Store paying 30%). Android / Chrome support is excellent.

**When PWAs win**: content-heavy apps, e-commerce, dashboards, internal tools, B2B apps. Twitter Lite famously launched as a PWA and saved 95% of bandwidth.

## Mobile BaaS (Backend-as-a-Service)

Some apps skip a custom backend entirely:

| Service | What |
|---|---|
| **Firebase** | Auth, Firestore (NoSQL), Cloud Functions, Storage, FCM (push), Crashlytics |
| **AWS Amplify** | Same family on AWS infra |
| **Supabase** | Postgres-backed open-source Firebase alternative |
| **Appwrite** | Self-hostable backend-as-a-service |

Pros: ship faster, no server to operate, scales automatically.

Cons:
- Lock-in (especially Firebase / Amplify).
- Costs balloon at scale.
- Complex queries become painful (Firestore is NoSQL-shaped).
- Migration off is expensive.

**Sweet spot**: prototypes, MVPs, B2C apps where you'll migrate to a custom backend once product-market-fit is found.

## What the backend cares about (regardless of mobile choice)

1. **Auth**: tokens (JWTs) stored in OS keystore on native; secure cookies for PWAs. Refresh-token flow for long-lived sessions.

2. **Push notifications**:
   - APNs (Apple) for iOS native + PWAs (with limits).
   - FCM (Firebase) for Android native + Web Push.
   - Hosted via Firebase, OneSignal, AWS Pinpoint, or your own service that talks to APNs/FCM.

3. **Offline**: API design must tolerate stale clients. ETags, conditional GETs, idempotency keys for POSTs from offline queues.

4. **Versioning**: clients are sticky. Your API must support v1 clients for ~1-2 years after v2 release. Mobile rollouts can be force-updated via min-version checks.

5. **Telemetry**: device + OS + app-version in every request log. Useful for "this bug only happens on iOS 15." Crashlytics / Sentry on the client.

6. **Asset CDN**: images / videos served from a CDN, not the API server.

## 2026 guidance

- **B2C app, performance matters**: React Native or Flutter. Native only if you have specific platform needs.
- **B2B / internal tools**: PWA. Cheaper, faster, available on more platforms.
- **Game / AR / hardware-deep**: native.
- **MVP / prototype**: PWA or Firebase + cross-platform.
- **You have a strong web team**: PWA before native.

## Summary

| Need | Pick |
|---|---|
| 60fps animations, full hardware access | Native |
| One codebase, near-native performance | Cross-platform (RN/Flutter) |
| Cheap, OK to compromise on perf | PWA or hybrid |
| Browser + mobile in one codebase | PWA |
| Web app you can't kill, ship to app store | Hybrid (Capacitor) |

Mobile choices change the backend less than people fear — REST/GraphQL endpoints, JWT auth, push integration, CDN for assets. The mobile decision is mostly client-side; the backend stays the same.

Next chapter: Networking (chapter 2).
