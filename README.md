# Android Permission Manager

Local permission auditing app. See [PROJECT_PLAN.md](PROJECT_PLAN.md).

## Phase 1
- Installed apps, declared permissions and grant state.
- Special access: accessibility, notification listener, device admin only.
- App-op and undefined permissions are shown as UNKNOWN.

## Build
JDK 17, Android SDK 35, Gradle 8.10.2: `gradle testDebugUnitTest assembleDebug`
