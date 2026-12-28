# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Potluck (Play listing name "PotLuckHub") is a native Android app, Kotlin + Jetpack Compose + Material 3, for the Potluck home-chef marketplace in Singapore (`https://potluckhub.io`). It is a thin client over the live production backend, with no local database and no mock data: catalogue, auth and bookings come from `https://api.potluckhub.io/api/v1`, and checkout and reviews come from the website origin `https://potluckhub.io/api`. Networking is OkHttp + kotlinx.serialization, images are Coil. The backend and web monorepo is at `/Users/alfredang/projects/tertiary/potluck`, and the SwiftUI twin is at `/Users/alfredang/projects/tertiary/mobile/iOS/potluckapp`. `CODEX.md` in this repo holds the same guidance for Codex; keep the two consistent.

## Identity (do not change)

- `applicationId`: `io.potluckhub.app`
- `namespace`: `io.potluckhub.app` (same as the applicationId).
- The manifest registers the `potluck://` scheme for the checkout return link.
- Published on the corporate Google Play account only. Never upload from a personal account.
- Current version: `versionName` 1.3, `versionCode` 131, minSdk 26, target/compileSdk 36.

## Commands

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME="$HOME/Library/Android/sdk"

./gradlew :app:assembleDebug     # debug APK
./gradlew :app:lintDebug         # Android lint

# Signed release AAB -> app/build/outputs/bundle/release/app-release.aab
set -a; source keystore/keystore.env; set +a
export POTLUCK_KEYSTORE="$PWD/keystore/potluck-release.jks"   # keystore.env has a stale path
./gradlew :app:bundleRelease

# Upload that AAB to Google Play and commit the edit
python3 scripts/play_upload.py [--track production] [--sa /path/to/service-account.json] [--name "release name"]
```

Single module `:app` (root project name `Potluck`), Gradle wrapper 8.11.1, AGP 8.7.3, Kotlin 2.0.21, JDK 17. Versions are written inline in the two `build.gradle.kts` files (no version catalog).

There are no tests: no `app/src/test`, no `app/src/androidTest`, and no test dependencies.

## Architecture

Eight files in one package, `app/src/main/java/io/potluckhub/app/`:

- `MainActivity.kt`: Navigation-Compose `NavHost` with four bottom tabs (`explore`, `dishes`, `bookings`, `profile`) plus `chef/{id}` and `dish/{id}`. The bottom bar is hidden on detail routes.
- `Api.kt`: a singleton with two request paths. `request()` targets `BASE` and unwraps the `{ success, data, error }` envelope. `webRequest()` targets `WEB_BASE` (checkout and reviews), where the body is the object itself and errors are non-2xx with `{ "error": "..." }`. Both throw `ApiException` with a user-readable message.
- `Auth.kt`: `AuthViewModel` persists access and refresh tokens in SharedPreferences (`potluck_auth`), restores the session with `auth/me` on launch, and keeps `Api.accessToken` in sync. A 401 anywhere becomes "Please sign in to continue."
- `Screens.kt` (Explore, Dishes, chef and dish detail, the `Cuisine` enum), `Account.kt` (Bookings, Profile, auth sheet, booking and checkout sheets), `Components.kt`, `Models.kt`, `Theme.kt`.
- Checkout: `Api.createCheckout` returns a hosted payment URL (Stripe, PayPal or HitPay) that opens in a Chrome Custom Tab. The web success page returns through `potluck://checkout/result`, which only brings the app forward; the checkout sheet polls `checkout/{orderId}` and polls again on `ON_RESUME`.

Config and secrets: there are no API keys, no `BuildConfig` fields and no manifest placeholders; both base URLs are constants in `Api.kt`. Release signing reads environment variables `POTLUCK_KEYSTORE` (default `keystore/potluck-release.jks`), `POTLUCK_KEYSTORE_PASSWORD`, `POTLUCK_KEY_ALIAS` (default `potluck`) and `POTLUCK_KEY_PASSWORD`. They are kept in `keystore/keystore.env`; the whole `keystore/` folder is gitignored.

## Product rules (from CODEX.md)

- Diner-first: the core journey is browse, book, eat. Chef onboarding and admin tooling do not lead the mobile experience.
- Explore and Dishes stay browsable without sign-in. Bookings and Profile require authentication.
- Register mobile users with role `customer`. Keep account deletion (`DELETE auth/account`) reachable from Profile.
- Cuisine filter slugs must match the backend menu categories exactly; do not add display-only filters the API cannot serve.
- Copy mirrors the website voice. UI stays within the existing cream, terracotta and teal palette in `Theme.kt`.

## Gotchas

- `scripts/play_upload.py` has no dry-run mode. One run uploads the AAB, sets the track release to `completed`, and commits the edit, which sends it for review. Its `RELEASE_NOTES` text is hardcoded in the script and must be edited for each release. It needs the `google-api-python-client` and `google-auth` Python packages and a Play service-account JSON (default path in `DEFAULT_SA`, which lives outside this repo).
- `scripts/play_upload.py` has an uncommitted edit to `DEFAULT_SA`; leave it unless asked.
- Prices are integer cents; always format with `money(...)`. Ratings arrive as a string on chefs and a number on menus; decode with `FlexDoubleSerializer`.
- Release builds use R8. `app/proguard-rules.pro` keeps serializers for `io.potluckhub.app.**` only.
- `versionCode` is 131 for 1.3; bump both values before a release. There is no `CHANGELOG.md`.
- The `Cuisine` enum in `Screens.kt` has nine entries including `thai`, while the slug list in `CODEX.md` has eight and omits it. Check the backend categories before changing either.
- The app has no debug or staging environment: registration, bookings, reviews and checkout from a debug build hit production.
