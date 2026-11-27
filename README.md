# Powercuff Fixed — Sileo/APT source

**Experimental package. Install only if you understand the risks.** This repository distributes `com.powercuff.roothide` version `1.3.5~source1` for iOS 16 and `iphoneos-arm64e`.

## Add to Sileo

Add this repository URL as a source:

`https://allantopwisdom-cell.github.io/powercuff-sileo/`

## Important notes

- The package uses a private iOS thermal-simulation API; behavior and compatibility are not guaranteed.
- The uploaded Debian package contains binaries, not the source code. This repository does not claim to provide reproducible builds or source-level verification.
- The package's own description says disable/off recovery is best-effort and a userspace restart is required after install, upgrade, or removal. Do not rely on uninstall alone to confirm recovery.
- Use the package only on a compatible iOS 16 arm64e jailbreak environment. Monitor device temperature and stop using it if behavior is abnormal.
- This repository is unsigned; Sileo/APT may display an unsigned-source warning.

The `.deb` is distributed as supplied by the repository owner. No guarantee of safety or suitability is made.
