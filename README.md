# Android APK Safety Checklist (India)

Indian Android users frequently encounter apps using similar "Yono" branding across both official banking services and casual mobile games. Before installing any Android package, always verify the package identifier and cryptographic signature to distinguish official banking apps like **SBI YONO** (`com.sbi.lotusintouch`) from casual Yono game apps and avoid lookalike or tampered APKs.

## 5-Step APK Verification Checklist

| Step | Verification Check | How to Verify / Command | What to Look For |
| --- | --- | --- | --- |
| 1 | **Package Name** | Inspect app listing or `aapt dump badging app.apk` | Confirm the exact reverse-domain ID (e.g., `com.sbi.lotusintouch` for official SBI YONO). |
| 2 | **Signing Certificate** | `apksigner verify --print-certs app.apk` | Verify the SHA-256 certificate digest matches the official publisher and shows no tampering. |
| 3 | **SHA-256 Checksum** | `sha256sum app.apk` | Compare the file hash against the developer's published checksum before installation. |
| 4 | **Dangerous Permissions** | `aapt dump permissions app.apk` | Flag unexpected permissions (SMS, Accessibility, Contacts, or Overlay) not needed for core functionality. |
| 5 | **Google Play Protect** | Device Settings > Security > Play Protect | Ensure Play Protect is enabled and reports no security warnings prior to launch. |

## Additional Reference

For a structured overview of casual game listings and package verification notes, see the [Yono Games Directory & APK Safety Guide](https://games-yono.com/).

---

*Disclaimer: Educational and informational reference only (18+). This checklist does not promote deposits, wagering, or downloading unverified APK files. Always obtain banking applications exclusively from official app stores and verified publisher channels.*
