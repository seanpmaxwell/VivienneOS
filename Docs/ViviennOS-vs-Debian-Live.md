# What's different from Debian Live

VivienneOS is built from the Debian 13 (trixie) Live GNOME ISO. This page
covers the differences between a standard Debian Live session and a
VivienneOS USB stick built with the default settings.

To customise your own build, see
[Section 4 of the installer guide](Installer.md#4-changing-future-builds).

## Stick and boot

Debian Live doesn't save changes between sessions by default. VivienneOS
uses a separate persistence partition to save your files, settings and
installed apps while keeping the base OS image read-only.

### Partition layout

Instead of writing the ISO directly to the stick, VivienneOS creates
three partitions:

| Partition | Size | Purpose |
|---|---|---|
| `VivienneOS` | 512 MB | EFI boot files |
| `LIVE` | 16 GB | Base operating system |
| `persistence` | Remaining space | Your files, settings and system changes |

### Boot menu

VivienneOS replaces Debian Live's boot and installer entries with the
following options:

- **VivienneOS** (default): Boots with persistence enabled.
- **Private session (read-only):** Discards session changes at shutdown,
  avoids using the PC's swap space and attempts to clear RAM at shutdown.
- **Advanced options:**
  - **Run from RAM:** Copies the system image into RAM while keeping
    persistence enabled.
  - **Private session, run from RAM:** Runs a Private session from RAM.
  - **Discrete GPU off:** Blocks the `nouveau` driver and powers off the
    NVIDIA GPU on supported hardware.
  - **Firmware settings:** Restarts into the PC's UEFI settings.

The boot menu uses a resolution of 1024×768 to keep the text readable
on 4K screens.

## Accounts and security

### User accounts

Debian Live has a single `user` account with passwordless `sudo` access.
VivienneOS separates everyday use from system administration.

| Account | Default password | Purpose | `sudo` access |
|---|---|---|---|
| `user` | `vivi` | Everyday use | No |
| `admin` | `vivi` | System administration | Yes |

When you need administrative privileges in GNOME, you'll be prompted
for the `admin` password.

**Change both default passwords after your first login.**

### Security defaults

| Setting | Debian Live | VivienneOS |
|---|---|---|
| Default password | `live` | `vivi` |
| Automatic login | Enabled | Disabled |
| `sudo` authentication | Passwordless | Password required |
| Calamares disk installer | Installed | Removed |
| Firewall | Disabled | Enabled (`ufw`) |

VivienneOS removes Calamares to prevent accidental installations that
could erase a disk.

The firewall blocks incoming connections by default, with an exception
for mDNS so you can discover local printers and casting devices.

## Updates

A standard installation handles package and kernel upgrades normally through `apt`. With persistence, updated files accumulate in the overlay and take up additional space. VivienneOS holds the kernel back from routine upgrades, so you update it separately with `sudo kernel-update`.

### Manual updates

VivienneOS removes `unattended-upgrades` and disables automatic updates
in GNOME Software. You decide when to update the system.

Run these commands from the `admin` account:

| Command | Purpose |
|---|---|
| `sudo routine-update` | Updates system packages and Flatpak apps, then checks the boot image. |
| `sudo kernel-update` | Upgrades the kernel separately. |
| `sudo check-boot-image` | Checks the current boot image. |

### Kernel and boot image

VivienneOS holds the kernel back from routine package upgrades. This
lets you update the rest of the system without replacing the kernel.

A backup boot image is kept on the stick in case the current one is
damaged.

## System

| Setting | Debian Live | VivienneOS |
|---|---|---|
| Hostname | `debian` | `vivienne` |
| Time zone | UTC | `America/Los_Angeles` |

VivienneOS sets the hardware clock to local time for compatibility with
Windows on dual-boot systems. Network time synchronisation is enabled.

### Build configuration

VivienneOS saves a copy of the settings used to build your system in
`/etc/vivienneos/build-config.json`. Passwords are excluded.

## Desktop and apps

### Terminal

VivienneOS replaces GNOME Terminal with Ptyxis, configured with:

- The name **Terminal** and the classic terminal icon.
- The **Ctrl+Alt+T** keyboard shortcut.
- A **Vivienne** profile with the Campbell colour scheme and dark style.
- Multi-line pastes that start on a new line instead of directly after
  the prompt.

### GNOME extensions

- **Desktop Icons NG:** Adds files, folders and shortcuts to the desktop.
- **Applications:** Adds an applications menu to the top-left corner.

The Extensions app is also installed so you can manage GNOME extensions.

### Preinstalled apps

VivienneOS adds Secrets for password management and GNOME Tweaks for
desktop customisation.

Flatpak is installed with Flathub enabled in GNOME Software. The
following Flathub apps come preinstalled:

- VLC
- Quadrapassel
- Sudoku
- Chess
- Mines

### Desktop defaults

| Setting | Default |
|---|---|
| Keyboard layouts | English (US), Japanese (Anthy) |
| Pinned apps | Firefox, Files, Text Editor, Terminal, VLC, Secrets and Software |
| Files right-click menu | Adds **Open in Terminal** and **New Empty File** |

### Documentation

Each account has a `Docs` folder containing the update guide. A desktop
shortcut named **Docs (Please read)** opens it.

## Appearance

| Setting | Debian Live | VivienneOS |
|---|---|---|
| Desktop and lock screen | Debian wallpaper | Vivi wallpaper |
| Login screen | Debian logo | VivienneOS wordmark |
| Accent colour | Blue | Teal |
| Window buttons | Close | Minimise, maximise and close |

VivienneOS also replaces the default Debian account pictures:

- `user`: Blue Vivi.
- `admin`: Red Vivi with a bow.
- New accounts: The user's initials.
