# FFXIV hudkit on system WebKitGTK 4.1

Use this on each EndeavourOS machine that runs the damage-meter overlay. The script change is in this repo. The package rebuild and the package removals are local to each machine.

`hudkit` 4.1.0 is the overlay. The AUR `webkit2gtk` package is an old WebKitGTK 2.50 build that keeps the 4.0 API and therefore needs the AUR `libsoup` 2.4 library. Arch already ships `webkit2gtk-4.1` (WebKitGTK 2.54) linked against `libsoup3` and the system `libjxl`. Point `hudkit` at that package. Do not rebuild WebKit, and do not install a newer AUR `libsoup` 2.4 package.

`webkitgtk-6.0` is the same WebKit engine built for GTK 4. `hudkit` is GTK 3. Leave it on `webkit2gtk-4.1`.

## 1. Confirm this machine is on the old chain

`hudkit` should be the only package that needs AUR `webkit2gtk`, and that package should be the only one that needs AUR `libsoup`:

```bash
pactree -r webkit2gtk
pactree -r libsoup
pacman -Q hudkit webkit2gtk webkit2gtk-4.1 libsoup libsoup3
```

Install the system WebKit if it is missing:

```bash
sudo pacman -S webkit2gtk-4.1 libsoup3
```

Stop if some other package still requires AUR `webkit2gtk` or AUR `libsoup`.

## 2. Rebuild hudkit against webkit2gtk-4.1

Work from the AUR checkout, usually `~/.cache/yay/hudkit`. If that directory is missing:

```bash
mkdir -p ~/builds && cd ~/builds
yay -G hudkit
cd hudkit
```

In the `PKGBUILD`, change the dependency:

```bash
depends=('gtk3' 'webkit2gtk-4.1')
```

In `prepare()`, rewrite the makefile module before the existing `install` rule is appended:

```bash
prepare() {
	cd "${srcdir}/hudkit"
	sed -i 's/webkit2gtk-4.0/webkit2gtk-4.1/' makefile
	echo -e 'install:\n\tinstall -D -m 755 hudkit $(DESTDIR)/usr/bin/hudkit' >> makefile
}
```

That `sed` is the same one-line change as upstream pull request 26. The AUR `PKGBUILD` still depends on `webkit2gtk`, so re-apply both edits if `yay` resets the file from the AUR git repo.

Build and install:

```bash
makepkg -si
```

The new binary must link 4.1 and libsoup 3:

```bash
readelf -d /usr/bin/hudkit | awk '/NEEDED/ && /webkit|soup/'
```

Expected lines:

```text
libwebkit2gtk-4.1.so.0
libsoup-3.0.so.0
```

`libwebkit2gtk-4.0` or `libsoup-2.4` means the makefile edit was missed. Install this package before removing anything.

## 3. Drop the libjxl 0.12 launcher workaround

`game-ffxiv-hud` still refuses to start unless `~/.local/lib/libjxl-0.12` exists, and it puts that directory on `LD_LIBRARY_PATH`. That was for an older AUR WebKit built against `libjxl.so.0.12`. System `webkit2gtk-4.1` links `libjxl.so.0.13`.

Delete the comment, the `libjxl012` check, and the `LD_LIBRARY_PATH` export. Leave the `hudkit` command and the `sed` console filter as they are. `game-ffxiv` only starts and stops this script, so it stays unchanged.

`bash/games/setup.sh` symlinks this file into `~/.local/bin`. A checkout that already has that symlink picks up the edit. A machine with a copied script needs the same edit in the copy.

## 4. Check the overlay before deleting the old stack

Launch the HUD the usual way, from `game-ffxiv` or `game-ffxiv-hud`. Confirm the damage meter appears, stays click-through, and still talks to the local parse socket. One report of this makefile change produced a window with no overlay.

Leave AUR `webkit2gtk` and AUR `libsoup` installed until that check passes. Putting the 4.0 WebKit package back is a multi-hour compile.

## 5. Remove the old packages and the leftover library

After the overlay checks out:

```bash
sudo pacman -Rns webkit2gtk libsoup
rm -rf ~/.local/lib/libjxl-0.12
```

`webkit2gtk-4.1` and `libsoup3` stay. They are official packages and other software uses them.
