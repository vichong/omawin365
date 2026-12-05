# Packaging

Local Arch packaging recipes, plus the recipe for Omarchy's package repository (OPR) in [`packaging/opr/omawin365`](../packaging/opr/omawin365), which builds a tagged release. v0.2.0 was the first release that is not a pre-release.

## The app package

- **`omawin365`** ([`packaging/app`](../packaging/app)): the app at `/usr/lib/omawin365/omawin365`, a `/usr/bin/omawin365` wrapper that puts `/usr/bin` first on the app's own `PATH` (for the distro's `xfreerdp3`), the desktop entry, icon and licences. It depends on `freerdp>=2:3.33.1`.

The app accepts the distro's FreeRDP 3.33.1 or a later 3.33 release, with SSO MIB and the external sign-in helpers off ([boundaries](BOUNDARIES.md)). Omarchy's mirrors carry 3.33.1 since Omarchy 4.6. The dependency has no upper bound on purpose: one would block system upgrades when Arch moves to 3.34, while the app's own check refuses an unreviewed version with a clear message.

Earlier releases also had an optional `omawin365-freerdp` package, a private FreeRDP build for security keys inside the Cloud PC while Omarchy shipped 3.32.2 ([FreeRDP#13741](https://github.com/FreeRDP/FreeRDP/issues/13741)). It was retired in v0.3.0; if it is installed, `sudo pacman -R omawin365-freerdp` removes it.

## Building

```sh
# App, from a committed checkout; the output directory must be new and outside the checkout:
python3 packaging/app/prepare-snapshot.py "$PWD" /tmp/omawin365-pkg
(cd /tmp/omawin365-pkg && makepkg)
```

`prepare-snapshot.py` archives the committed `HEAD` (never working-tree edits) and writes a checksummed `PKGBUILD`. The `VERSION` file is the release version: at its `v<VERSION>` tag you get that release (`0.1.0-rc.2` → `pkgver=0.1.0rc2`); otherwise `pkgver=<release>.local<commit>`. `omawin365 --version` and About show the same version. A plain `make` from a git checkout shows `VERSION` at the release tag and `VERSION+git.<commit>` (plus `.dirty`) elsewhere.

More detail is in [`packaging/README.md`](../packaging/README.md).
