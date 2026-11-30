# VOW – mobile app project (Android + iOS)

This folder wraps the VOW web app (`www/index.html`) into real Android and iOS apps using Capacitor.

## 1. Install (on your computer)
- Install Node.js (https://nodejs.org, LTS version)
- For Android: Android Studio
- For iOS: a Mac with Xcode (no Mac? use a cloud build service such as Codemagic or Ionic Appflow)

## 2. Build the apps
```bash
npm install
npx cap add android
npx cap add ios        # Mac only
npx cap sync
npm run android        # opens Android Studio -> press Run
npm run ios            # opens Xcode -> press Run
```
Before publishing, change `appId` in `capacitor.config.json` to your own unique ID (example: `com.yourname.vow`). It cannot be changed after release.

## 3. Icon and splash screen
Put a 1024x1024 `icon.png` and a 2732x2732 `splash.png` in a folder named `assets`, then run:
```bash
npm install -D @capacitor/assets
npx capacitor-assets generate
```

## 4. Publish
| Store | Account | Cost |
|---|---|---|
| Google Play | Play Console | $25 one time |
| Apple App Store | Apple Developer Program | $99 per year |

- Android: in Android Studio use Build > Generate Signed Bundle (AAB), upload it in Play Console.
- iOS: in Xcode use Product > Archive > Distribute, then finish in App Store Connect.

## Camera and microphone permissions (needed for video)
After `npx cap add ios` / `npx cap add android`, add these once:

**iOS**: open `ios/App/App/Info.plist` and add:
```xml
<key>NSCameraUsageDescription</key>
<string>VOW uses your camera for live video dates.</string>
<key>NSMicrophoneUsageDescription</key>
<string>VOW uses your microphone so people can hear you on video dates.</string>
```
**Android**: open `android/app/src/main/AndroidManifest.xml` and add inside `<manifest>`:
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

## 5. What the stores will REQUIRE for a dating app
Apple and Google review dating apps strictly. Without these, the app will be rejected:
1. **Real backend.** Accounts and photos must be stored on a server (for example Supabase), not only in the phone. Apple rejects apps that are just a website in a box.
2. **Account deletion inside the app** (required by both stores).
3. **Report and block** buttons on every profile, plus a way to remove abusive users (required for user-generated content).
4. **18+ only:** set the age rating to 18+ and verify age at sign-up.
5. **Privacy policy and terms** published at a public web address, with a clear explanation of how photos, orientation and location are used.
6. **Safety tools:** photo verification and moderation are strongly recommended.
7. **Native features** help the review (camera for photos, push notifications for new matches).

## How the app works now (video only, no text chat)
- **Discover**: Tinder-style swipe deck with a match % on every card. ♥ like, ✕ pass, ✦ start a live video date with that person right away.
- **Spark**: Omegle / Azar-style. Tap **Start video**, your camera opens and you're connected live with someone new. Each call starts blurred for 8 seconds. Swipe left for next, swipe right to keep. Both keep = match.
- **After a match**: a 3-second countdown, then the video call opens directly (or tap Not now).
- **Matches**: tap a match to video call them. ⚑ to report, block or unmatch.
- **Profile**: everything from setup, plus **Delete my account**.
- **VOW Gold (membership)**: free users see Spark calls fully blurred with only the person's age (no name, no city), and Spark matches stay hidden as "🔒 Someone, 27". Gold (49 MAD/week, 99 MAD/month, 399 MAD/6 months) unblurs calls and matches and shows names. People matched from Discover are never blurred, because you already saw their profile.

> Prototype: the other people are 10 demo profiles with scripted replies, and all data stays on the phone.

## Next steps we should build
1. Supabase backend (login, database, photo storage)
2. **Real Spark matchmaking**: a waiting queue table plus Supabase Realtime channels for live chat. Pair people by gender preference, age range and marriage timeline.
3. Real profiles in the swipe cards, real matches, and chat
4. **Moderation for live chat** (essential, since random chat with strangers is the riskiest feature): store reports on the server, auto-filter abusive text, rate-limit Next skipping, ban repeat offenders, verify age and photos.
5. **Real two-way video** (WebRTC). Today your own camera is real but the other person is a demo. Use a video service such as LiveKit, Agora or Daily (easiest), or WebRTC with Supabase Realtime for signaling plus a TURN server.
6. **Video safety**: automatic nudity detection on video frames, a blur on the first seconds of every random call (already in the app), and fast report review. Random video with strangers is exactly where Omegle failed, so stores will check this closely.
7. **Real payments for Gold**: Apple and Google require their own in-app purchase system for subscriptions inside apps (you can't use a card form or PayPal). The simplest way with Capacitor is RevenueCat (`@revenuecat/purchases-capacitor`). Create the 3 subscription products in App Store Connect and Play Console, and check membership on the server, not only on the phone. Apple and Google keep 15–30% of each payment.
8. Push notifications
