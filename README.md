# Ambilight downloads

[Download the latest release](https://github.com/danielschleindlsperger/ambilight-releases/releases/latest)

Ambilight sets a steady color or syncs the strip to a selected display.
Choose Standard for smooth transitions or Horror for deep shadows and quick flashes.
The hidden agent starts at login. Close the vendor lighting app before enabling it.

- **macOS 13 or later** — Extract `Ambilight-macOS.zip`, move `Ambilight.app` to
  your Applications folder and open it. Enable screen recording access for Screen
  Sync. The universal build is ad hoc signed and has no Apple notarization.
- **Windows 11 x64** — Extract `Ambilight-Windows11-x64.zip` and run
  `install.cmd`. Open Ambilight from Start. The Windows executables do not have
  Authenticode signatures.

Starting with 0.4.0, Ambilight checks for releases daily and offers
**Install & Restart** in Settings. Existing installations need one manual upgrade.
Apply your lighting changes first. Screen capture permission may need renewal on macOS.

## Verification

The app verifies a signed version and both download hashes using the public key
embedded in the installed app. For manual verification, obtain a trusted copy of
`update-public.pem` and download `update.txt`, `update.sig` and your ZIP alongside it.

```sh
openssl dgst -sha256 -verify update-public.pem -signature update.sig update.txt
```

Check the version in the first line and compare the SHA-256 shown for your file
with `shasum -a 256 Ambilight-macOS.zip` on Mac or
`Get-FileHash .\Ambilight-Windows11-x64.zip` in PowerShell.
