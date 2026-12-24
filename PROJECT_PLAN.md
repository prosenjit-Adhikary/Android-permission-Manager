# Android Permission Manager — Project Plan

**Project type:** Personal-use Android privacy, permission auditing and defensive forensics tool  
**Status:** Planning; implementation must follow the audit-first roadmap.  
**Primary goal:** Identify which installed apps request, receive, and actually use sensitive Android permissions, investigate suspicious activity with preserved evidence, and assess device, OS and cellular-network security risks.

## 1. Product goals

The application should help its owner determine:
- Which apps declare sensitive permissions and which permissions are currently granted.
- Which apps have special access such as Accessibility, Usage Access, Notification Listener, VPN, overlay, or device-admin privileges.
- What evidence is available that an app accessed a protected resource, and when.
- Whether an app accessed location while in the background.
- Which apps communicate with known tracking or analytics domains.
- Which device vulnerabilities may apply to the installed Android version and security patch level.
- Whether available cellular-network observations show suspicious anomalies.
- How to preserve, analyze and report user-authorized forensic evidence.
- Which protective action can be taken without permanently changing configured permissions.

The app is for personal use. It should be offline-first, process data locally, avoid paid APIs/services, require no root for its standard feature set, and request only the access needed for an enabled feature.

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

### M09 — Android Vulnerability Intelligence
- Detect Android release, build fingerprint and security patch level using supported platform APIs.
- Maintain a locally stored vulnerability catalogue sourced from official Android Security Bulletins and other reviewed vendor advisories.
- Match known CVEs and affected-version/patch ranges against the device information actually available.
- Classify findings as Affected, Potentially affected, Patched, Not applicable or Unknown; explain the matching evidence.
- Track vendor/OEM patch information and known gaps where reliable data exists.
- Provide offline catalogue updates through a free, user-initiated or scheduled download mechanism; verify update integrity and source.
- Include CVE identifier, severity, affected component, patch reference, source date and remediation guidance.
- Never infer exploitability solely from an Android version string; vendor backports and build-specific fixes can change applicability.
- Do not exploit vulnerabilities or run intrusive exploit tests. This module is defensive inventory and intelligence only.

### M10 — Cellular Surveillance and Network Anomaly Detection
- Collect only cellular/network metadata exposed through public Android APIs and explicitly authorized acquisition methods.
- Where available, record serving-cell identity and technology, MCC/MNC, TAC/LAC, signal measurements, registration changes and observation timestamps.
- Identify unusual cell identity changes, unexpected technology downgrades (including 2G fallback where observable), and inconsistent network observations.
- Maintain a local, user-visible history and correlate observations with device/network context.
- Use explainable heuristic indicators and confidence levels; distinguish ordinary mobility, coverage changes and roaming from suspicious anomalies.
- Clearly label unsupported or unavailable radio information.
- Do not claim definitive IMSI-catcher/fake-base-station detection from ordinary Android telemetry.
- Advanced radio analysis may require compatible chipset/vendor support, privileged access or specialized external equipment; root is not a requirement for the standard app.
- Do not collect or expose other subscribers' identifiers or intercept communications.

### M11 — Digital Forensics and Incident Response (DFIR)
A dedicated, consent-based forensic workflow for collecting/importing, preserving, analyzing and reporting artifacts from the owner's device.

**A. Consent-based acquisition**
- Require explicit user consent and show the exact artifact categories and acquisition method before collection.
- Support local collection of artifacts available to an ordinary Android app, including app/package metadata, permission and special-access snapshots, available AppOps/usage evidence, security events and app-provided diagnostic exports.
- Support user-authorized import of external acquisition outputs such as Android bugreports, ADB/Shizuku-assisted collections and AndroidQF-style forensic packages, subject to format validation.
- Support manual import of APKs and other user-selected evidence files for offline inspection.
- Record acquisition method, device/build context, collector version, collection start/end time, and unavailable artifact categories.
- Never imply that a standard app can read other apps' private data, all system logs, deleted data or complete historical activity.

**B. Evidence preservation and chain of custody**
- Preserve imported originals as read-only evidence; analyze working copies.
- Calculate SHA-256 hashes at acquisition/import and verify hashes before and after analysis/export.
- Record evidence ID, source, filename/type, byte size, acquisition timestamp, hash, custody events and any integrity-verification result.
- Use append-only, tamper-evident audit records where practical; document that local storage alone cannot guarantee forensic-grade tamper resistance against a compromised/rooted device.
- Keep device clock/time-zone context and distinguish event time from collection time.
- Never silently modify, delete, or overwrite source evidence.

**C. Forensic analysis**
- Build a unified timeline from available app installation/update metadata, permission/special-access changes, AppOps and usage records, security events, network metadata and imported logs.
- Parse supported Android bugreport and acquisition artifacts with version-aware parsers.
- Inspect suspicious APKs: manifest permissions/components, package metadata, signing certificate and signature status, SDK levels, exported components and selected suspicious API/behavior indicators.
- Match known IOCs from reviewed, versioned local threat-intelligence feeds.
- Apply transparent heuristics for suspicious combinations of permissions, services, accessibility use, persistence indicators and network destinations.
- Correlate findings across Permission Monitor, Network Intelligence, Cellular Anomaly Detection and Vulnerability Intelligence.
- Show the evidence and reasoning behind each finding, including false-positive caveats.

**D. Findings, confidence and response**
- Assign severity and confidence independently.
- Use statuses such as Confirmed indicator, Suspicious, Informational, No indicator observed, Unknown and Unavailable.
- A missing IOC or clean scan must never be presented as proof that the device is uncompromised.
- Provide safe next-step guidance, evidence-preservation advice and user-controlled export.
- Do not automatically delete apps, alter evidence, contact third parties or perform destructive remediation.

**E. Forensic reporting**
- Generate offline PDF and machine-readable JSON reports.
- Include device/build context, scope, consent, acquisition methods, timestamps, evidence inventory, SHA-256 hashes, findings, IOC/rule-set versions, confidence, limitations and analysis history.
- Clearly separate raw observations, derived indicators and analyst interpretation.
- Allow the user to export selected evidence and report locally.

**DFIR safety and platform boundary:** No covert collection, no bypass of Android sandbox/security boundaries, no unauthorized access to another person's device, and no claims of complete forensic visibility or guaranteed spyware detection. MVT and AndroidQF are methodology/reference projects, not a promise that their full capabilities can be embedded in an ordinary Android app.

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
| Optional elevated acquisition | ADB / Wireless Debugging / Shizuku |
| Forensic file hashing | Android/JVM SHA-256 APIs |
| Forensic artifact parsing | Modular, version-aware Kotlin parsers |
| Vulnerability intelligence | Local versioned CVE/advisory catalogue |
| Cellular observations | Supported Android telephony APIs; capability-gated |
| Testing | Unit tests, parser fixtures, instrumented tests, emulator and physical-device matrix |

Use a modular architecture with clear boundaries between platform capability discovery, data collection, evidence preservation, parsing, policy evaluation, UI, persistence and enforcement. External reference projects must undergo maintenance, license, dependency, security and Android-compatibility review before any code or dependency is reused. Prefer independently implemented, documented parsers and rules where practical.

## 4. Permission, observation and evidence model

Every permission/access finding must represent these as separate facts:
1. **Declared** — requested in the app manifest.
2. **Granted** — currently granted by Android.
3. **Special access** — enabled through a special system settings surface.
4. **Observed use** — evidence that access actually occurred.
5. **Background evidence** — evidence of use while the app was not foregrounded.
6. **Enforcement capability** — whether this device/build can safely apply a temporary action.

Every forensic artifact must additionally carry provenance:
- **Source** — API, system export, user-selected file or authorized acquisition tool.
- **Acquired at** — collection timestamp, including timezone/device-clock context where known.
- **Integrity** — SHA-256 hash and verification status for files.
- **Coverage** — artifact categories available, unavailable or not collected.
- **Interpretation** — raw observation versus derived heuristic/IOC finding.

Never merge these into one ambiguous “permission active” or “device clean” status. Use states such as Granted, Denied, Observed, Not observed, Unavailable and Unknown. “Not observed” must not be presented as proof that access never happened.

## 5. Security and privacy requirements

- Local-first processing; no account or cloud service required.
- No paid API or paid service dependency.
- No collection or upload of personal content.
- Encrypt sensitive local records where appropriate.
- Minimize retention of network metadata.
- Explain every requested permission and why the auditor needs it.
- No hidden monitoring, stealth mode or collection from another person's device.
- No bypass of Android security boundaries.
- Require confirmation before disruptive enforcement actions and before forensic acquisition.
- Preserve source evidence and verify hashes for forensic files.
- Log and verify restoration after every temporary system override.
- Gracefully degrade on unsupported Android versions and OEM builds.
- Treat threat feeds, imported files and parsed content as untrusted input; validate size, format and parser boundaries.
- Do not execute imported APKs or evidence during static analysis.
- Keep forensic data local and give the user explicit export and retention controls.

## 6. Development roadmap

### Phase 0 — Repository and platform audit
- Inspect repository structure, Gradle/AGP configuration, min/target SDK and CI.
- Establish supported Android versions and test devices.
- Build a permission/API capability matrix before implementation.
- Record architectural decisions and known platform limitations.
- Review candidate forensic/reference projects for license, maintenance, security and reuse constraints.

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

### Phase 8 — Android Vulnerability Intelligence
- Official advisory/CVE data model and local catalogue.
- Device build/patch matching and vendor-backport caveats.
- Offline matching tests and update integrity checks.

### Phase 9 — Cellular Surveillance and Anomaly Detection
- Telephony API capability audit on target devices.
- Cell/network observation history where permitted.
- Heuristic indicators, false-positive tests and unavailable-state handling.
- No unsupported claim of definitive IMSI-catcher detection.

### Phase 10 — DFIR foundation and evidence preservation
- Consent and acquisition-scope UX.
- Evidence inventory, immutable original handling and SHA-256 hashing.
- Chain-of-custody/audit event model.
- Import validation and parser fixture corpus.

### Phase 11 — DFIR analysis and reporting
- Bugreport and supported acquisition artifact parsers.
- APK static inspection and signing metadata.
- IOC matching and explainable heuristic analysis.
- Unified event timeline and confidence-rated findings.
- Offline PDF/JSON report export and integrity verification.

### Phase 12 — Hardening and release
- Security review, privacy review and forensic integrity review.
- Malformed/oversized input and parser-fuzz testing.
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
- Vulnerability matches traceable to advisory/CVE sources, patch-level evidence and applicability caveats.
- Cellular anomaly findings based only on supported observations, with confidence and false-positive caveats.
- Consent-based forensic acquisition/import with documented scope and source.
- SHA-256 evidence hashes, integrity verification and custody/audit history.
- Original evidence preserved separately from analysis outputs.
- APK inspection, IOC matching and timeline results traceable to supporting evidence.
- Reports that include limitations, unavailable artifacts and confidence; no claim of guaranteed spyware detection.
- Automated tests, malformed-input tests and physical-device validation across supported Android versions.
- No paid API/service dependency and no required root access.

## 8. Initial engineering rule

**Audit first, enforce second; preserve first, analyze second.** Phase 0 must inspect the actual repository and Android platform capabilities before implementation choices are finalized. Do not introduce a broad permission, enforcement, acquisition or parsing mechanism until its Android-version behavior, security implications, data provenance and rollback/integrity path are tested.

## 9. Research and technical references

These projects and resources are research/design references, not automatic runtime dependencies:
- **Android Security Bulletins:** official Android vulnerability and patch information; primary reference for M09.
- **SnoopSnitch:** cellular security research and radio-anomaly methodology; advanced features have device/chipset and privilege constraints.
- **AIMSICD:** experimental cellular-security research; treat as a historical/research reference, not a production dependency without a fresh maintenance and security audit.
- **GrapheneOS:** OS-level privacy/security design ideas such as scoped access and network/sensor controls; these are not generally reproducible by an ordinary third-party app.
- **MobSF:** APK static/dynamic analysis methodology; review licensing and isolate any analysis environment before considering reuse.
- **Amnesty MVT:** forensic artifact and IOC-analysis methodology; it is an investigator-oriented toolkit, not proof that a consumer app can access all required artifacts.
- **AndroidQF:** reference for user-authorized Android forensic acquisition workflows; imported outputs must be validated and their provenance retained.
- **iVerify and Lookout:** mobile threat-defense and telemetry concepts; do not claim equivalent OS-level visibility from a normal app.
- **EFF Surveillance Self-Defense:** privacy education and threat-modeling guidance.

Before reusing any code, dataset or library, audit its current license, maintenance status, transitive dependencies, security posture and Android compatibility. Prefer methodology and independently implemented features over copying unreviewed code.
