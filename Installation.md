## Windows

Each [release](https://github.com/shinsterneck/stratagram/releases) has an installer
(`stratagram-X.Y.Z-windows-x64-setup.exe`) and the same as a zip to unpack anywhere.

The installer asks whether to install for you or for everyone, adds Stratagram to the Start menu
and opens `.stratagram` files with it (a choice in the installer). The uninstaller takes the app,
its menu entry and the file type out again; your settings stay.

For unattended installs: `/VERYSILENT` installs without questions, `/ALLUSERS` or `/CURRENTUSER`
picks for whom.

## Linux

**Arch Linux and derivatives** (AUR):

```sh
yay -S stratagram-bin    # the prebuilt app, installed in seconds
yay -S stratagram        # built from source (needs Rust)
```

Both install the menu entry, the icon, the `.stratagram` file type and the details software
centers show, and replace each other.

**Other distributions:** each release has `stratagram-X.Y.Z-linux-x86_64.tar.gz`, laid out like
`/usr`. It is built on Arch Linux, so it needs Qt 6 as new as Arch's (currently 6.12) with Qt
Quick and Qt Svg; on older distributions, [[build it from source|Building from source]]. For your
user only:

```sh
tar -xzf stratagram-*-linux-x86_64.tar.gz --strip-components=1 -C ~/.local
update-mime-database ~/.local/share/mime
```

## In the browser

Nothing to install: open <https://stratagram.app/editor/>, or an example:
<https://stratagram.app/editor/#file=../examples/berlin-hq.stratagram>. It can also be installed
as an app that works offline; see [[Browser editor]].

## In NetBox

The NetBox plugin (NetBox 4.5 to 4.7) is on PyPI:

```sh
sudo /opt/netbox/venv/bin/pip install netbox-stratagram
```

See [[NetBox plugin]].

## Version

The version shows in the lower right corner of the window; `stratagram --version` prints it.
Releases are tagged `vX.Y.Z` in git.
