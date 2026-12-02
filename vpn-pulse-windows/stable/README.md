# VPN Pulse Windows — versioned update packages

## v2.7 — unified equal-sized cards, user test release

- Binary ZIP: `VPN-Pulse-Windows-v2.7-portable.zip`
- SHA-256 ZIP: `31c6b579932ac1246dc3f6fbc278b37f72165499f8e863214b8b1c8eebcf8e30`
- SHA-256 EXE: `99324be8899b525699ffd33fbe59b6cfbc5585a2aa3b92dda390256ab486b9b6`
- Private source SHA: `a41fdb721aec9191703cc577e28d1c67d21e2515` (current main adds docs only)
- Windows self-hosted CI: run `46872483908`, SUCCESS
- Equal profile cards in circles, rectangles or compact stack modes. Auto still shows A–E and connection counts.
- **Promoted for the device owner's in-place GUI/update test.** Real GUI appearance, menu click, update restart and persistence are not yet independently verified.
- Keep an old EXE backup for rollback.

## v2.6 — Auto display switch (candidate for Windows GUI validation)

- Binary ZIP: `VPN-Pulse-Windows-v2.6-portable.zip`
- SHA-256 ZIP: `75fed0943714c87316408231b60fa4c4a92b354bd5c1bbbc093f3a4382f3b523`
- SHA-256 EXE: `f9171f05b9e966e05ba26ca05c6e692a244d18f29b094139b5a4543cd07799e3`
- Private source SHA: `6aef8bd323434b74f6e079379cec7fd556e74761`
- Windows self-hosted CI: run `46863826251`, SUCCESS
- Added five compact rectangular A–E bars and `Вид Auto` switch; saves preference in `floating.json`
- The actual Windows panel appearance and end-to-end update restart have **not** been verified by the device owner

## v2.5 — preserved previous update package

- Binary ZIP: `VPN-Pulse-Windows-v2.5-portable.zip`
- SHA-256 ZIP: `eb7176a20bd98a3b67f3bcdbf76874bcbf4419a8810520c50b7a63f4c24db5ef`
- SHA-256 EXE: `f37a79e6cdee9229a6d24bb3bd7be6c02e6512151d9a338d723eaa6342bb3a7e`
- Private source SHA: `cdd811e0c1b31ad29f74d75c2debebec25ab8659`

This public folder contains only versioned binary packages and limited metadata.
Never publish source code, actual VPN profiles, secrets, or logs.

Rollback: restore the saved v2.5 executable or repoint the update feed to the v2.5 checksum.

