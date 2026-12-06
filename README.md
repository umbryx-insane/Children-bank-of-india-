# Children Bank of India (CBI)

Phase 1 native Android app for supervised family savings and learning. Package: `com.fzn.childrenbank`. Firebase project: `fznishere-43af3`.

## Build

Install Android SDK platform 35 and Gradle 8.7+, then run `./gradlew assembleDebug` or use the GitHub Actions release workflow. The release workflow expects `GOOGLE_SERVICES_JSON`, `RELEASE_KEYSTORE_BASE64`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, and `RELEASE_KEY_PASSWORD` repository secrets.

## Firebase setup

Enable Phone Authentication and deploy `firestore.rules`. The first admin must be provisioned by an authorized operator in Firestore; the client never treats a local flag as an admin credential. Configure SHA-1/SHA-256 for the Android app.

## Security note

Firestore rules protect ownership and role checks. True server-side atomic approval, duplicate UTR reservation, expiry enforcement, and idempotent balance/ledger updates require a trusted backend or callable Cloud Function; this Spark-compatible client uses Firestore transactions for best-effort balance updates and intentionally does not claim guarantees the client cannot enforce.

The app is not an RBI-licensed bank. It is a supervised family savings and learning app.
