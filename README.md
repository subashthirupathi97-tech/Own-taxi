# OWN TAXI – three Android app starter

Includes three separate Flutter app projects:
- `customer/` – passenger booking interface
- `driver/` – driver availability and earnings interface
- `admin/` – operations dashboard

Brand: OWN TAXI | Theme: black and yellow | Languages: Tamil + English UI toggle | Intended service area: Tamil Nadu.

## Important status
These are installable-app source project starters, not compiled APKs. This workspace does not include the Flutter SDK or Android SDK, so APK compilation cannot be performed here. The current screens use demo/placeholder data. A real multi-user taxi service needs a shared backend (authentication, database, dispatch, GPS, notifications, fare engine, payments, audit logs), maps and payment provider configuration, plus security and field testing.

## Build each APK
Install Flutter and Android Studio, then in each app folder run:
```bash
flutter pub get
flutter build apk --release
```
The resulting APK is at `build/app/outputs/flutter-apk/app-release.apk`.

## Before public launch
Configure application IDs, Firebase or another backend, Google Maps key and billing, OTP provider, FCM, payment gateway, fare policies, driver KYC, privacy policy, terms, support contacts, and production signing keys. Never put private service credentials in source control.
