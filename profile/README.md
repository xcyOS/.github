<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/banner.svg"><img src="assets/banner.svg" alt="xcyOS: Zero overhead. Void underneath." width="100%"></picture></p>

<h3 align="center">A Linux distribution that owns its stack, from the boot guard to the last pixel.</h3>

<p align="center">Built on <a href="https://voidlinux.org">Void Linux</a>. The desktop, the installer and the updater are written in Rust and ship with two tuned kernels as one product.</p>

<p align="center">
  <a href="https://os.xcy.cx"><b>Website</b></a> ·
  <a href="#the-desktop"><b>Desktop</b></a> ·
  <a href="#three-styles-fifteen-themes"><b>Styles</b></a> ·
  <a href="#apps-of-our-own"><b>Apps</b></a> ·
  <a href="#under-the-hood"><b>Under the hood</b></a> ·
  <a href="#an-update-you-can-take-back"><b>Rollback</b></a> ·
  <a href="#where-it-stands"><b>Status</b></a>
</p>

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/modern.png"><img src="assets/tour.webp" alt="The oxcyde desktop in use: the canvas moves under the dot grid, the launcher finds a setting, the control panel opens, and the look changes from modern to terminal, pixel and light" width="100%"></picture></p>

## Three promises

| **Quiet** | **Whole** | **Reversible** |
|:--|:--|:--|
| An idle desktop redraws nothing. No polling loops: every part sleeps until something happens. | One product, one version, one update. The compositor and the shell speak the same typed language. | On btrfs, the default, every update is snapshotted first. If the machine fails to boot twice, it goes back by itself. |

## The desktop

**oxcyde** puts your windows on an infinite canvas. Pan, zoom and pinch with
the trackpad; the screen is a view onto a plane that never ends, and every
monitor is its own view.

| | |
|:--|:--|
| <img src="assets/widgets.png" width="480" alt="Desktop widgets: clocks, calendars, the moon, a countdown and notes"> | <img src="assets/settings.png" width="480" alt="The colour settings with all fifteen themes, in the theme midnight"> |
| **Widgets** that live on the desktop itself | **One click** recolours the desktop and its apps |

- **`xcywm`**, the compositor: redraws only what changed, blurs in one pass,
  and has night light, wallpaper and variable refresh rate built in.
- **`xcysh`**, the shell: bar, dock, launcher, notifications, settings and
  lock screen in one process.
- **`xcygreet`** signs you in. **`xcyfiles`**, **`xcyview`**, **`xcyplay`** and
  **`xcyshot`** are the files, pictures, media and screenshots.

## Three styles, fifteen themes

Every theme works in every style, dark or light, and the apps and the login
screen follow. The picture at the top starts in **modern** in the theme **noir**, which
a new install starts with.

| | |
|:--|:--|
| <img src="assets/terminal.png" alt="The terminal style in the theme phosphor"> | <img src="assets/pixel.png" alt="The pixel style in the theme violet"> |
| **Terminal**: frames, sharp lines and a mono font | **Pixel**: a pixel font and whole-pixel shapes |

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/themes.png"><img src="assets/themes.webp" alt="The fifteen themes in the modern style, one after the other: noir, phosphor, amber, ice, violet, ember, mono, acid, neon, sakura, blood, arctic, moss, midnight and abyss" width="100%"></picture></p>

<p align="center"><img src="assets/light.png" alt="The modern style in the theme ice, light" width="100%"></p>

<sub>The panels are drawn by the shell itself and laid out over a plain backdrop with sample data.</sub>

## Apps of our own

Four apps made for this desktop. Pick them while you install, or add one later
with `sudo oxcy pkg group add octo`. All are off unless you choose them.

| App | What it does |
|:--|:--|
| [**octo**](https://github.com/avoidableslop/octo) | a file manager that also shows where your disk space went |
| [**tokengraph**](https://github.com/avoidableslop/tokengraph) | how many tokens your AI coding tools use, and what they cost |
| [**evevoid**](https://github.com/avoidableslop/evevoid) | the market, industry, intel and war desks of EVE Online |
| [**endlessvoid**](https://github.com/xcyOS/endlessvoid) | endless walls for the infinite canvas, and an ASCII generator |

## Under the hood

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/layers.svg"><img src="assets/layers.svg" alt="Layer by layer: what xcyOS owns (desktop, system tool, kernels, boot guard, signed repository, image builder) and what each is built on" width="100%"></picture></p>

- **Two tuned kernels.** BORE scheduler, Clang ThinLTO, `-O3`. One runs on any
  x86-64 machine, one is built for Zen 4 and Zen 5; the installer reads the
  processor's flags and picks.
- **Fitted to the machine.** Drivers, firmware and services are installed only
  for the hardware that is there.
- **Signed delivery.** Packages go to `testing` first and move to `stable`
  unchanged. An update takes only a package list that the release key signed,
  and never an older one.
- **Encrypted if you want it.** LUKS2, Limine and btrfs snapshots you can boot
  into, all from the installer.

## An update you can take back

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/way-back.svg"><img src="assets/way-back.svg" alt="The way back: a snapshot, an update, two failed boots, then the boot guard starts the last good snapshot; after it come the previous packages and the rescue kernel" width="100%"></picture></p>

```sh
sudo oxcy update      # a snapshot on btrfs, then the new packages
sudo oxcy rollback    # keep the snapshot you booted into
oxcy doctor           # what is wrong, and how to fix it
```

One command, **`oxcy`**, installs, updates, repairs and configures the system.
On your machine it links nothing but Rust's standard library.

## Small

All programs of the desktop and the system tool together are 73.3 MB on disk.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/still/footprint.svg"><img src="assets/footprint.svg" alt="The size on disk of every program: xcywm 20.2 MB, xcysh 14.3 MB, 73.3 MB for all of them" width="100%"></picture></p>

## Where it stands

xcyOS 0.1.0 is an early version, in active development.

- [**Install image**](https://github.com/xcyOS/pkgs/releases/tag/image-2026-12-27), 236 MB. It downloads
  the system, about 1.6 GB, while it installs.
- [**Signed packages**](https://github.com/xcyOS/pkgs/releases/tag/v0.1.0) of version 0.1.0.

**This is a test image**: it has run in virtual machines only, and it erases
the disk you choose.

| Repository | What it is |
|:--|:--|
| **oxcy** | the source of the whole system, private for now |
| [**web**](https://github.com/xcyOS/web) | the source of [os.xcy.cx](https://os.xcy.cx) |
| [**pkgs**](https://github.com/xcyOS/pkgs) | the signed packages and the install image |
| [**kernel**](https://github.com/xcyOS/kernel) | the kernel recipe and experiments |
| [**infra**](https://github.com/xcyOS/infra) | the tool that builds the installation image |
| [**xcycontrol**](https://github.com/xcyOS/xcycontrol) | the control center: firewall, AppArmor, services, kernels and more |
| [**xcygui-oxcyde**](https://github.com/xcyOS/xcygui-oxcyde) | a UI toolkit for Wayland programs in Rust, in the look of the desktop |
| [**neo**](https://github.com/xcyOS/neo) | an HDR video player on Vulkan and Wayland; not in 0.1.0 yet |
| [**endlessvoid**](https://github.com/xcyOS/endlessvoid) | the wallpaper and ASCII generator |
| [**apps**](https://github.com/xcyOS/apps) | side apps: the Claude Desktop installer and appbench |

## Standing on

[Void Linux](https://voidlinux.org) ·
[driftwm](https://github.com/malbiruk/driftwm) ·
[smithay](https://github.com/Smithay/smithay) ·
[neri](https://github.com/HamzaAkramv15/neri) ·
[yami](https://github.com/Trendorin/yami) ·
[CachyOS](https://github.com/CachyOS/linux) ·
[Omarchy](https://github.com/omacom/omarchy-pkgs) ·
[Ryoku](https://github.com/Ryoku-dev/ryoku)

<sub>xcyOS is an independent Linux® distribution based on Void Linux. It is not affiliated with, sponsored by or endorsed by the Void Linux project. Linux® is the registered trademark of Linus Torvalds in the U.S. and other countries.</sub>
