# Heckeroid OS — `frameworks/base`

Fork of [`LineageOS/android_frameworks_base`](https://github.com/LineageOS/android_frameworks_base) (`lineage-24.0`) with **Heckeroid OS** customizations for Android 17.

| Field | Value |
| :--- | :--- |
| **Upstream Base** | [`LineageOS/android_frameworks_base`](https://github.com/LineageOS/android_frameworks_base) (`lineage-24.0`) |
| **Branch** | `lineage-24.0` |
| **Checkout Path** | `frameworks/base` |
| **Manifest** | [`its-hecker/heckeroid_android`](https://github.com/its-hecker/heckeroid_android) |

---

## Heckeroid OS Changes on Top of `lineage-24.0`

### Spoofing, Attestation & Root Privacy
- Ported HeckerOS-owned spoofing packages:
  - `android.security.spoof.HeckerSpoofConfig`
  - `android.security.trickystore.*` (`AttestationUtils`, `CertificateGenerator`, `CertificateHacker`, `KeyBoxManager`, `TrickyStoreService`)
  - `android.security.gameprops.GamePropsSpoofService`
  - `android.security.pif.*`
  - `com.android.server.spoof.HeckerSpoofConfigStore`
  - `com.android.server.pm.HeckerRootVisibility`
- Wired hooks into `ActivityThread.java`, `ApplicationPackageManager.java` (`hasSystemFeature`), `AndroidKeyStoreSpi.java`, and `AndroidKeyStoreKeyPairGeneratorSpi.java`.
- Ported Axion PIF native virtualization to Android 17.
- Per-user root manager package privacy (`HeckerRootVisibility`).
- *Note:* PixelOS-specific `PropImitationHooks` and `KeyboxImitationHooks` references were intentionally omitted because LineageOS does not carry them.

### App Compatibility & Signature Test Mode (CorePatch)
- `HeckerAppCompatibility` with opt-in custom ROM visibility policy and native handshake.
- Per-app compatibility policies and scoped runtime overrides (`Settings.java`).
- Default-off `userdebug` package signature test mode (CorePatch) scoped strictly to explicitly selected user apps, with fail-closed checks on missing packages and preserved trust checks.

### SystemUI, Fonts & Display
- Single glass surface for the notification shade and one-swipe shade dismiss from full Quick Settings.
- Frame-equivalent blur update coalescing in SystemUI.
- Guarded system-wide emoji customization layers.
- Opt-in hysteresis for native low-brightness refresh-rate blocking.

---

## Related Repositories

- [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) — Hub README, Heckeroid Lab suite, and build guide
- [`heckeroid_android_packages_apps_Settings`](https://github.com/its-hecker/heckeroid_android_packages_apps_Settings) — Matching Settings UI for Spoofing / Play Integrity / Face Enrollment
- [`heckeroid_android`](https://github.com/its-hecker/heckeroid_android) — Top-level manifest
- [`Heckeroid-OS-Coral-Local-Manifest`](https://github.com/its-hecker/Heckeroid-OS-Coral-Local-Manifest) — `coral` local manifest & build script

---

## Credits

Based on [`LineageOS/android_frameworks_base`](https://github.com/LineageOS/android_frameworks_base) with ports inspired by Evolution X, Axion, and VoltageOS. Maintained by [Hecker (`its-hecker`)](https://github.com/its-hecker).
