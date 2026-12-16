# Android 16 / Galaxy M52 — December 2026 security audit

**Target:** Samsung Galaxy M52 5G (`m52xq`, Snapdragon 778G / `sm7325`)  
**UN1CA branch:** `sixteen`  
**Work branch:** `security/2026-12-01-m52xq`  
**Requested security patch level:** `2026-12-01`

## Important status

This file is an audit and integration checklist, **not evidence that the ROM is patched**. The UN1CA repository is a Samsung firmware repackaging/build system. It does not contain the full AOSP source trees needed to compile the upstream Framework, System, Bluetooth, NFC, Media, or Telephony fixes listed below. The current M52 target configuration selects Samsung firmware `SM-M526BR/BTU/355568761234563`.

Do not set `ro.build.version.security_patch=2026-12-01` until the applicable fixes have been integrated and verified in the shipped components. A build using unchanged older stock binaries must not be advertised as December 2026 security patched.

## Bulletin scope

Google's December 2026 bulletin says the `2026-12-01` level covers the Framework and System entries below; `2026-12-05` adds additional vendor-component fixes. The AOSP version column marks these entries as applicable to Android 16.

### Framework — Android 16 applicable

| CVE | Android bug | Upstream component / change |
| --- | --- | --- |
| CVE-2026-58860 | A-503541238 | [Bluetooth](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/01cb44f098bee1fe8c8e1106d5927ea1aa58a00e) |
| CVE-2026-59054 | A-514736436 | [frameworks/native](https://android.googlesource.com/platform/frameworks/native/+/4bfcfae7e733494e78018aa48b23a9a02f402b62) |
| CVE-2026-59034 | A-514734952 | [frameworks/av](https://android.googlesource.com/platform/frameworks/av/+/43f77cd6efb1947ca11399cd92e8908e5b17a22b) |
| CVE-2026-59056 | A-514735540 | [frameworks/base](https://android.googlesource.com/platform/frameworks/base/+/f27399fcac01a69bffaf7da9999af2967cbc74a9) |
| CVE-2026-59050 | A-514860635 | [frameworks/base](https://android.googlesource.com/platform/frameworks/base/+/e6f3e352fd4d6148478dade0a8e9d01ba47bed14) |
| CVE-2026-59063 | A-527036926 | [frameworks/base](https://android.googlesource.com/platform/frameworks/base/+/26542ae20df1ea7cc60dc80809ebc329b12a5cbd) |

### System — Android 16 applicable

| CVE | Android bug | Upstream component / change |
| --- | --- | --- |
| CVE-2026-55268 | A-522373202 | [Bluetooth](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/01cb44f098bee1fe8c8e1106d5927ea1aa58a00e) |
| CVE-2026-58820 | A-522366268 | [NFC](https://android.googlesource.com/platform/packages/modules/Nfc/+/52c0818d37fcfdd62c7aae26e7011496d5c66b68) |
| CVE-2026-59062 | A-540563975 | [CellBroadcastService](https://android.googlesource.com/platform/packages/modules/CellBroadcastService/+/3e6a435e44934142f32e0077930f11555b550ce6) |
| CVE-2026-104156 | A-522373556 | [NFC](https://android.googlesource.com/platform/packages/modules/Nfc/+/36b577bc16d2d4b49f135cc4ccb79091296c5d27) |
| CVE-2026-59061 | A-517378591 | [MediaProvider](https://android.googlesource.com/platform/packages/providers/MediaProvider/+/a6ebf1b290df548374ab8901aa15684e479563a0) |
| CVE-2026-55260 | A-517377772 | [Telephony](https://android.googlesource.com/platform/packages/services/Telephony/+/ba3c68f022f30332abacb10fd6aaea1208be7342) |
| CVE-2026-59049 | A-514744718 | [system/gsid](https://android.googlesource.com/platform/system/gsid/+/fd02230047b89f9f0b471db2842e00cf07f67973) |
| CVE-2026-59051 | A-515033319 | [system/apex](https://android.googlesource.com/platform/system/apex/+/6150c7d97f7932e85e0a8973d7ad96c998e2d314) |

The bulletin also lists System entries whose updated AOSP versions do not include Android 16; they are not included in the Android 16 upstream shortlist above. Vendor-specific Samsung and Qualcomm fixes must be assessed separately against the M52's actual firmware and proprietary components.

## Integration plan / acceptance criteria

1. Obtain a current, authentic M52 stock firmware package and inspect its build fingerprint, SPL, CSC, modem, boot/vendor images, and bundled APEX/APK versions.
2. Compare the firmware's actual components against the upstream fixes above and the Samsung/Qualcomm vendor bulletin. Do not assume an AOSP commit automatically applies to Samsung's modified binary.
3. Where Samsung has shipped fixed proprietary or framework components, integrate the compatible firmware components using UN1CA's existing firmware extraction and blob workflow. Preserve M52-specific radio, camera, fingerprint, display, and partition configuration.
4. For AOSP components that UN1CA actually builds from source, apply the corresponding upstream commits in their real source repositories, resolve conflicts against the exact Android 16 base revision, and run the upstream tests. UN1CA itself is not that source checkout.
5. Build the ROM, inspect the final image/ZIP contents, verify the effective SPL and component versions, and boot-test on an M52 before declaring the level.
6. Only after all applicable `2026-12-01` issues and previous bulletin obligations are covered should the build declare SPL `2026-12-01`.

## Current completion state

- [x] Isolated work branch created from `sixteen`.
- [x] December 2026 Android 16 bulletin entries and upstream references inventoried.
- [ ] M52 stock firmware package received and audited.
- [ ] Samsung/Qualcomm vendor fixes verified.
- [ ] Compatible fixes integrated into the actual shipped components.
- [ ] ShellCheck and ROM build passed.
- [ ] Final image and device boot/security verification passed.

## Primary references

- [Android Security Bulletin — December 2026](https://source.android.com/docs/security/bulletin/2026/2026-12-01)
- [Samsung Mobile Security](https://security.samsungmobile.com/)
