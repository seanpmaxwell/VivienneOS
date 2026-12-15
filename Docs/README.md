# VivienneOS

## Contents

- [Statement of Purpose](#statement-of-purpose)
- [Installer](Installer.md)
- [VivienneOS vs Debian Live](ViviennOS-vs-Debian-Live.md)
- [Troubleshooting](troubleshooting/)
  - [Fingerprint Reader](troubleshooting/fingerprint-reader-fix/readme.md)

## Statement of Purpose

### Why VivienneOS

I built VivienneOS around Debian and GNOME because of how stable that
combination was on my Dell XPS with an NVIDIA graphics card. I wanted
something practical enough to use as my daily driver, with a read-only
boot option for when operational security matters.

Here's what I changed from Debian Live:

- **Persistence and Private mode.** Your files, settings and apps survive
  reboots. In Private mode, changes made during the session are discarded
  at shutdown.
- **Security defaults.** You get separate, password-protected user and
  admin accounts. The firewall is enabled by default, and the installer
  that can erase disks is removed from the live system.
- **Update safeguards.** The kernel is held back from routine upgrades.
  The boot image is checked after every update, and a backup is kept.
- **Hardware support.** Secure Boot works, the boot menu is readable on
  4K screens, and you can disable the discrete GPU on laptops.
- **Desktop changes.** The desktop has a more Windows-like layout, with
  preinstalled Flathub apps, Ptyxis as the terminal and Vivi branding.

For the full list, see [What's different from Debian Live](ViviennOS-vs-Debian-Live.md).

### Why Debian Live?

#### Advantages of a live system with persistence

- **Read-only base system.** Updates and other changes are written to a
  separate persistence partition rather than the base OS image. A bad
  update can still break your working environment, but it doesn't modify
  the original image.
- **Easy reset.** Wipe the persistence partition to return to a clean
  system without reinstalling.
- **Portability.** Debian Live detects hardware at each boot, making it
  easier to use the same stick across different PCs.
- **Less wear on the stick.** Keeping the base system in a compressed,
  read-only image can reduce writes to flash storage.

#### Advantages of a standard installation on a USB stick

- **Updates.** You can upgrade the system normally with `apt`, including
  the kernel. With persistence, updated files accumulate in the overlay
  and take up additional space. VivienneOS holds the kernel back, so you
  need to rebuild the stick to move to a newer kernel.
- **Speed and storage.** There's no overlay overhead, and your available
  space isn't limited by the size of the persistence partition.
- **Full disk encryption.** It's straightforward to set up.

#### Conclusion

VivienneOS is a good fit if you want a daily driver you can carry between
PCs, reset without reinstalling and boot in read-only mode when needed.
The trade-off is that you'll need to manage persistence space and rebuild
the stick occasionally. If you prefer unrestricted system upgrades or
straightforward full disk encryption, a standard installation may suit
you better.
