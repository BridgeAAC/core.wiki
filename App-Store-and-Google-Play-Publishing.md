# App Store & Google Play Publishing Guide

This guide walks through building, code signing, and publishing **BridgeAAC** (`org.bridgeaac.app`) to the **Apple App Store** and the **Google Play Store**.

---

## 1. Quick Reference & Identity

- **Application ID / Bundle ID**: `org.bridgeaac.app`
- **Application Name**: `BridgeAAC`
- **Official Repository**: `https://github.com/bridgeaac/core`
- **Support Contact**: `support@bridgeaac.org`
- **License**: MIT (Open Source, Free Forever)
- **Monetization**: Completely Free ($0.00, No in-app purchases, No subscriptions, No ads)
- **Data Collection**: None (100% offline-first, no tracking, zero telemetry)

---

## 2. Google Play Store (Android)

### Prerequisites
- Active Google Play Developer account ($25 one-time registration fee).
- Java Development Kit (JDK 17+) with `keytool` and `jarsigner`.
- Android SDK / Android Studio (or command-line tools).

### Step 1: Keystore Generation
Generate your release signing key using `keytool`:

```bash
keytool -genkey -v \
  -keystore bridgeaac-release-key.jks \
  -alias bridgeaac \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

Keep `bridgeaac-release-key.jks` in a secure location and back it up.

### Step 2: Building the Release App Bundle (`.aab`)
Google Play Console requires `.aab` for all new app releases:

```bash
# 1. Build web application assets
npm run build

# 2. Sync into Android Capacitor project
npx cap sync android

# 3. Compile release bundle
cd android
./gradlew bundleRelease
```

The output file is located at:
`android/app/build/outputs/bundle/release/app-release.aab`

Sign the bundle:
```bash
jarsigner -verbose \
  -sigalg SHA256withRSA \
  -digestalg SHA-256 \
  -keystore bridgeaac-release-key.jks \
  android/app/build/outputs/bundle/release/app-release.aab \
  bridgeaac
```

*(Note: To produce an installable `.apk` for family testing or sideloading, run `./gradlew assembleRelease`)*.

### Step 3: Google Play Console Configuration
1. **Create App**:
   - App name: `BridgeAAC`
   - Default language: `English (United States)`
   - App or game: `App`
   - Free or paid: `Free`
2. **Dashboard Policy Tasks**:
   - **Privacy Policy**: `https://bridgeaac.org` (or link to GitHub `DISCLAIMER.md`).
   - **App Access**: All functionality is available without restriction or credentials.
   - **Ads**: No, my app does not contain ads.
   - **Content Rating**: Complete questionnaire (result: PEGI 3 / Everyone).
   - **Target Audience**: All ages (Ages 5 and under through 18+). Families program accepted.
   - **Data Safety**: No user data collected or shared.
3. **Upload Store Listing Graphics**:
   - Icon: `store-assets/google-play/hi-res-icon-512x512.png`
   - Feature Graphic: `store-assets/google-play/feature-graphic-1024x500.png`
   - Phone Screenshots: `store-assets/google-play/phone/` (`01` to `06`)
   - 10-inch Tablet Screenshots: `store-assets/google-play/tablet-10in/` (`01` to `06`)
4. **Create Release**:
   - Navigate to **Release** -> **Production** -> **Create new release**.
   - Upload `app-release.aab`.
   - Add release notes and click **Review release** -> **Start rollout to Production**.

---

## 3. Apple App Store (iOS, iPadOS, macOS)

### Prerequisites
- Active Apple Developer Account ($99/year).
- Mac with Xcode **OR** Linux machine with `xtool`.

### Option A: Building on a Mac with Xcode
1. Sync web assets:
   ```bash
   npm run ios:sync
   ```
2. Open the Swift project:
   ```bash
   open Package.swift
   ```
3. In Xcode:
   - Select target **BridgeAAC**.
   - Under **Signing & Capabilities**, select your Apple Developer Team.
   - Bundle Identifier: `org.bridgeaac.app`.
   - Select destination **Any iOS Device (arm64)**.
   - Click **Product** -> **Archive**.
   - Click **Distribute App** -> **App Store Connect** -> **Upload**.

### Option B: Building on Linux with `xtool`
1. Export xtool path:
   ```bash
   export PATH="$PWD/.xtool-bin:$PATH"
   ```
2. Sync the web bundle:
   ```bash
   npm run ios:sync
   ```
3. Run the release IPA build command:
   ```bash
   npm run ios:ipa
   ```
   When prompted for Darwin SDK on first build, supply the path to `Xcode.xip` downloaded from Apple Developer Portal.

### App Store Connect Setup
1. Log in to [App Store Connect](https://appstoreconnect.apple.com).
2. Click **My Apps** -> **+** -> **New App**:
   - Bundle ID: `org.bridgeaac.app`
   - Name: `BridgeAAC`
   - Primary Language: `English (U.S.)`
   - SKU: `bridgeaac-core-001`
3. Enter Metadata:
   - Subtitle: `Free Offline AAC Speech Board`
   - Category: Primary `Education`, Secondary `Medical`
   - Upload Screenshots:
     - 13" iPad Pro: `store-assets/apple-app-store/ipad-pro-13/`
     - 6.5" iPhone: `store-assets/apple-app-store/iphone-6.5/`
4. App Privacy:
   - Declare **Data Not Collected**.
5. Select the uploaded build from TestFlight and click **Submit for Review**.

---

## 4. Immediate Family Support Contact

For any questions regarding App Store submission, clinical board setup, or emergency communication issues:
- **Email**: `support@bridgeaac.org`
- **Documentation**: [Troubleshooting & FAQ](Troubleshooting-and-FAQ)
- **Legal & Disclaimer**: [Legal and Medical Disclaimer](Legal-and-Medical-Disclaimer)
