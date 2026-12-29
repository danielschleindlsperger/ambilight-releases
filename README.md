# Ambilight downloads

[Download the latest release](https://github.com/danielschleindlsperger/ambilight-releases/releases/latest)

Ambilight sets a steady color or syncs the strip to a selected display.
Choose Standard for smooth transitions or Gaming for deep shadows and vivid highlights.
The hidden agent starts at login. Close the vendor lighting app before enabling it.

- **macOS 13 or later** — Extract `Ambilight-macOS.zip`, move `Ambilight.app` to
  your Applications folder and open it. Enable screen recording access for Screen
  Sync. The universal build is ad hoc signed and has no Apple notarization.
- **Windows 11 x64** — Download **Ambilight-Setup-x64.exe** (from 0.4.1).
  If you installed an earlier Windows build, close Settings and run its
  `uninstall.cmd` once first. Open Setup, choose whether to start at sign-in
  and click **Install**. Open Ambilight from Start. To remove the app, use
  **Settings → Apps → Installed apps → Ambilight → Uninstall**. Your lighting
  settings are retained. The Windows ZIP is for in-app updates. Windows may
  show an unknown publisher warning because there is no Authenticode certificate.

Starting with 0.4.0, Ambilight checks for releases daily and offers
**Install & Restart** in Settings. Existing installations need one manual upgrade.
Apply your lighting changes first. Screen capture permission may need renewal on macOS.

## Verification

For 0.4.1 and later, download `SHA256SUMS` and `SHA256SUMS.sig` beside your
download. Use a trusted copy of `update-public.pem` and OpenSSL to verify
the checksum list before comparing the hash of your download.

```sh
openssl dgst -sha256 -verify update-public.pem -signature SHA256SUMS.sig SHA256SUMS
```

Look for **Verified OK**. Check your file against the matching line in
`SHA256SUMS` using `shasum -a 256 Ambilight-macOS.zip` on Mac or
`Get-FileHash .\Ambilight-Setup-x64.exe` in PowerShell.

The app verifies a signed version and both update hashes using its embedded
public key. To check a v0.4.0 ZIP manually, run
`openssl dgst -sha256 -verify update-public.pem -signature update.sig update.txt`
and compare the ZIP's SHA-256 with its line in `update.txt`.
