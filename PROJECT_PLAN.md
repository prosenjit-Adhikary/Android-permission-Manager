# Android Permission Manager — Project Plan

**Project type:** Personal-use Android privacy and permission auditing tool  
**Status:** Planning only; no application implementation is included in this commit.  
**Primary goal:** Identify which installed apps request, receive, and actually use sensitive Android permissions, with special attention to location tracking and background access.

## 1. Product goals

The application should help its owner determine:
- Which apps declare sensitive permissions and which permissions are currently granted.
- Which apps have special access such as Accessibility, Usage Access, Notification Listener, VPN, overlay, or device-admin privileges.
- What evidence is available that an app accessed a protected resource, and when.
- Whether an app accessed location while in the background.
- Which apps communicate with known tracking or analytics domains.
- Which protective action can be taken without permanently changing configured permissions.

The app is for personal use. It should be offline-first, process data locally, avoid paid APIs/services, and request only the access needed for an enabled feature.

## 2. Core modules

### M01 — App Inventory and Permission Discovery
- Enumerate installed applications where Android package-visibility rules allow it.
- Record package name, app label, version and available metadata.
- Enumerate manifest-declared permissions.
- Inspect granted runtime permissions and supported special-access states.
- Categorize normal, dangerous, signature, privileged, runtime and special permissions.
- Clearly distinguish unavailable information from a clean result.

### M02 — Permission Activity and AppOps Monitor
- Inspect AppOps modes and usage information where Android version and granted access permit it.
- Record available timestamps, operation types, foreground/background context and attribution details.
- Track observation coverage and data gaps.
- Do not claim a permission was used merely because it was declared or granted.
- Historical access data exposed to third-party apps varies by Android release and OEM.

### M03 — Location Tracking Detector
- Inspect precise, approximate and background-location grants.
- Identify apps with location access capability and available evidence of actual access.
- Highlight background location access and repeated access where evidence is available.
- Show source, timestamp, observation window and confidence for each finding.
- Distinguish GPS/location permission access from network-based location inference; the latter cannot always be observed from a normal app.

### M04 — Sensitive Resource Auditing
Cover all permission and special-access categories exposed by the device:
- Location, camera and microphone.
- Contacts, calendar, phone, call logs and SMS.
- Photos, videos, audio, storage and all-files access.
- Nearby devices, Bluetooth, Wi-Fi and network-related permissions.
- Sensors, activity recognition and health/body-sensor permissions where present.
- Notifications, notification-listener access and full-screen intent.
- Accessibility services, usage access, overlays and modify-system-settings access.
- Install-unknown-apps, device administrator, VPN and battery-optimization exemptions.
- Exact alarms and other release- or vendor-specific permissions.

Maintain a version-aware permission catalogue; do not assume every permission exists on every Android release.

### M05 — Privacy Risk Analyzer
- Evaluate combinations of declared, granted, special and observed access.
- Flag unexpected background access, excessive privileges and known risky configurations.
- Use explainable rules and evidence rather than unsupported accusations.
- Assign severity and confidence separately.
- Allow local allowlists and user-defined policies.

### M06 — Network and Tracker Intelligence
- Optional local VPNService-based per-app traffic observation/filtering, subject to Android VPN constraints.
- Associate traffic with an app where Android provides reliable attribution.
- Identify known tracker/analytics domains using an updatable local ruleset.
- Provide DNS/domain, connection metadata, timestamps and app attribution where available.
- Do not promise visibility into encrypted HTTPS payloads or the exact personal data transmitted.
- Warn that Android normally permits only one active VPN at a time and VPN use may conflict with another VPN or enterprise profile.

### M07 — Temporary Protection and Enforcement
Provide explicit, user-controlled actions:
- Monitor only.
- Temporary network block for a selected app through the local VPN, when enabled.
- Temporary AppOps restriction only where supported access is available.
- Force-stop only through a supported elevated mechanism such as ADB/Shizuku, when available.
- Restore/rollback and verify any temporary override.
- Record every action, previous state, requested state, result, expiry and restoration result.

**Non-negotiable configuration policy:** Never silently or permanently revoke an app's Android permissions, alter its persistent permission grants, uninstall it, or reset system settings.

**Platform limitation:** A normal third-party Android app cannot universally deny every other app's permission or force-stop arbitrary apps. Some operations require shell-level access (for example, ADB/Shizuku) and may vary by Android release/OEM. AppOps changes are still changes to system-managed runtime state even when temporary; therefore they must be explicit, reversible and verified. If safe rollback cannot be guaranteed, the action must not be offered.

### M08 — Audit, Evidence and Reports
- Store findings locally using Room.
- Maintain an append-only action/audit history where practical.
- Show timestamps, source API, observation window, evidence and confidence.
- Export a user-controlled report.
- Provide data-retention controls and a clear local-data deletion option.

## 3. Proposed technical stack

| Area | Proposed technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose |
| Local persistence | Room |
| App and permission inventory | PackageManager |
| Usage context | UsageStatsManager, subject to user-granted Usage Access |
| Operation inspection | AppOpsManager and supported shell-level inspection |
| Background scheduling | WorkManager |
| Network observation/filtering | Android VPNService |
| Optional elevated access | ADB / Wireless Debugging / Shizuku |
| Testing | Unit tests, instrumented tests, emulator and physical-device matrix |

Use a modular architecture with clear boundaries between platform capability discovery, data collection, policy evaluation, UI, persistence and enforcement.

## 4. Permission and observation model

Every permission/access finding must represent these as separate facts:
1. **Declared** — requested in the app manifest.
2. **Granted** — currently granted by Android.
3. **Special access** — enabled through a special system settings surface.
4. **Observed use** — evidence that access actually occurred.
5. **Background evidence** — evidence of use while the app was not foregrounded.
6. **Enforcement capability** — whether this device/build can safely apply a temporary action.

Never merge these into one ambiguous “permission active” status. Use states such as Granted, Denied, Observed, Not observed, Unavailable and Unknown. “Not observed” must not be presented as proof that access never happened.

## 5. Security and privacy requirements

- Local-first processing; no account or cloud service required.
- No paid API or paid service dependency.
- No collection or upload of personal content.
- Encrypt sensitive local records where appropriate.
- Minimize retention of network metadata.
- Explain every requested permission and why the auditor needs it.
- No hidden monitoring, stealth mode or collection from another person's device.
- No bypass of Android security boundaries.
- Require confirmation before disruptive enforcement actions.
- Log and verify restoration after every temporary system override.
- Gracefully degrade on unsupported Android versions and OEM builds.

## 6. Development roadmap

### Phase 0 — Repository and platform audit
- Inspect repository structure, Gradle/AGP configuration, min/target SDK and CI.
- Establish supported Android versions and test devices.
- Build a permission/API capability matrix before implementation.
- Record architectural decisions and known platform limitations.

### Phase 1 — App inventory and permission discovery
- Installed-app inventory.
- Manifest-declared and granted permission views.
- Special-access inventory.
- Version-aware permission catalogue and tests.

### Phase 2 — Activity evidence
- Usage Access onboarding.
- AppOps capability discovery.
- Permission operation history where exposed.
- Evidence provenance and coverage reporting.

### Phase 3 — Location tracking detection
- Location grant and background-location analysis.
- Available access history and foreground/background correlation.
- Repeated-access alerts and report.

### Phase 4 — Full sensitive-permission audit
- Camera, microphone, contacts, communication, media, sensors, connectivity and special access.
- Android-version and OEM compatibility tests.

### Phase 5 — Privacy risk analysis
- Explainable rule engine.
- Risk and confidence levels.
- Local policies, allowlists and alerts.

### Phase 6 — Network intelligence
- Optional VPNService implementation.
- Per-app attribution and domain analysis.
- Known tracker ruleset and VPN compatibility handling.

### Phase 7 — Temporary enforcement
- Capability-gated AppOps controls.
- Optional ADB/Shizuku integration.
- Per-app temporary network blocking.
- Force-stop where supported.
- Rollback, expiry and restoration verification tests.

### Phase 8 — Hardening and release
- Security review and privacy review.
- Battery, memory and performance testing.
- Android/OEM compatibility matrix.
- CI checks, signed APK and user documentation.

## 7. Definition of done

The project is not complete merely because it lists permissions. Completion requires:
- Clear separation of declared, granted, special and observed access.
- Coverage reporting for every permission category supported by the device.
- Evidence-based location/background-access findings.
- Honest Unknown/Unavailable handling when Android withholds data.
- Explainable risk findings with timestamps and provenance.
- Temporary enforcement only when the device supports it safely.
- Verified rollback and proof that persistent permission grants remain unchanged.
- Automated tests and physical-device validation across supported Android versions.
- No paid API/service dependency and no required root access.

## 8. Initial engineering rule

**Audit first, enforce second.** Phase 0 must inspect the actual repository and Android platform capabilities before implementation choices are finalized. Do not introduce a broad permission or enforcement mechanism until its Android-version behavior, security implications and rollback path are tested.
