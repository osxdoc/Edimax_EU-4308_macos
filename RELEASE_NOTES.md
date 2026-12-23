# v0.1.3 — Effective installer checks, crash recovery, and fewer session resets

Download **Edimax-EU-4308-macOS-0.1.3.zip**, extract the complete folder, and run `Install.command`. Keep the folder for `Uninstall.command`. Neither operation requires Xcode or a compiler. This version supersedes v0.1.2.

- Makes three installer checks effective: the staged driver checksum, the staged service definition checksum, and the service program path. macOS Bash 3.2 ignored their failures, so incomplete checksum manifests were accepted.
- Identifies the current boot by `kern.bootsessionuuid` instead of `kern.boottime`, which moves when the clock is set and could block interface recovery, installation, and removal after a crash.
- Drops malformed USB receive batches instead of restarting the Ethernet session. They are counted in `RX-errors`.
- Raises the USB transmit timeout from 100 ms to 5 s, so Ethernet PAUSE frames no longer trigger a session restart.
- Closes a race that could lose a stop signal while waiting for the adapter.
- Warns instead of restarting endlessly under `launchd` when the `AX88179` network service was deleted.
- Adds timestamps to log messages and writes `[STATS]` hourly instead of every minute.
- Makes shell test assertions and script syntax checks able to fail, and keeps `make test` from overwriting packages in `dist/`.

Includes a universal arm64/x86_64 executable targeting macOS 14+, both Finder scripts, service helper/definition, license, source revision, and SHA-256 checksums. Verify the download with `shasum -a 256 -c Edimax-EU-4308-macOS-0.1.3.zip.sha256`.

**Validation:** automated sanitizer, installer, staging, locking, rollback, location, recovery, package, and diagnostic tests pass. The driver changes in this version have not been validated with live LAN traffic, including the longer transmit timeout, receive batch dropping, and crash recovery. Intel, older macOS versions, first-download Gatekeeper approval, sleep/wake, VPNs, and multi-hour sustained load also remain untested.

**Recovery limits:** if an older driver crashed and left `feth0`/`feth1` behind, restart the Mac before installing this version. A forced kill between interface creation and ownership recording requires manual inspection.

**Signing:** ad-hoc signed, without Developer ID or Apple notarization; [Gatekeeper may require explicit approval](https://support.apple.com/en-us/102445). The BPF/feth architecture remains experimental; this package contains no DriverKit extension.
