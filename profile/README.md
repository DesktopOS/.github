# DesktopOS

DesktopOS is a desktop operating system written from scratch, with its own kernel, drivers,
file system, window system and UI framework. It supports enough of POSIX to run software such
as zsh, Python, OpenSSH, Git and Chromium. It runs on 64-bit PCs, including two laptops, and
on 64-bit ARM in QEMU.

| Repository | What it holds |
|---|---|
| [DesktopOS](https://github.com/DesktopOS/DesktopOS) | The system: kernel, drivers, services, libraries, applications, the software built into the system image, and the patched LLVM that compiles it. Start here. |
| [DesktopOS-Ports](https://github.com/DesktopOS/DesktopOS-Ports) | Third-party software built against the system's SDK and installed as application bundles: Chromium, Git, FFmpeg, Doom, Quake III Arena's engine and more. |

The [latest release](https://github.com/DesktopOS/DesktopOS/releases/latest) has an image for a
virtual machine on a Mac with Apple silicon or on Linux, and one to write to a USB stick for a
PC. Each release has a [set of ports](https://github.com/DesktopOS/DesktopOS-Ports/releases/latest)
built for it, which the running system installs from a Terminal.

DesktopOS is a personal project and an experiment, not a product: nothing about it is stable.
