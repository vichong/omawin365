# Packaging recipes

Local Arch packaging for OMAWIN365. See [docs/PACKAGING.md](../docs/PACKAGING.md) for the overview and build commands.

The former `freerdp/` recipe (the optional `omawin365-freerdp` provider) was retired in v0.3.0, once Omarchy's stock `freerdp` reached 3.33.1.

## `app/`: application

- `PKGBUILD.in` is a template; `prepare-snapshot.py` turns it into a real recipe:

  ```sh
  python3 packaging/app/prepare-snapshot.py "$PWD" /new/empty/dir
  ```

  It archives the **committed** `HEAD` (never working-tree edits), reads the template and wrapper from that same commit, and writes `PKGBUILD`, the source archive, the wrapper and `snapshot.json` with their checksums. The output directory must be new and outside the checkout.
- The version comes from the `VERSION` file. At its `v<VERSION>` tag the package is that release (`0.1.0-rc.2` gives `pkgver=0.1.0rc2`). Any other commit gives `pkgver=<release>.local<commit>`. The build passes the version to qmake as `OMAWIN365_VERSION`, which `omawin365 --version` and About show.
- The build passes makepkg's `CFLAGS`, `CXXFLAGS` and `LDFLAGS` to qmake. `check()` validates the desktop entry only; run `make test` from a checkout for the full suites.
- **Install layout:** `/usr/lib/omawin365/omawin365`, plus the `/usr/bin/omawin365` wrapper (`omawin365-launcher`). The wrapper puts `/usr/bin` first on the app's own `PATH`, without `LD_LIBRARY_PATH`, so the distro's `xfreerdp3` is used. The package depends on `freerdp>=2:3.33.1`. Also installed: the desktop entry, the icon, the MIT licence, third-party notices and the Omarchy wordmark attribution.

## `opr/omawin365/`: Omarchy package recipe

The recipe for OPR (`omacom/omarchy-pkgs`): a `PKGBUILD` that builds the tagged GitHub release archive, and `.omarchy/package.json`, which watches GitHub releases for tags `vX.Y.Z`. It installs the same layout as `app/` and depends on the distro `freerdp`.

An older user-local install (`~/.local/bin/omawin365` or a user desktop entry) can shadow the packaged one; remove it when switching.
