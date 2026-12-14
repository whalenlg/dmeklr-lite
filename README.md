# DME+KLR lite

Prebuilt packages of the 944 Turbo DME + KLR simulator and its dashboard:
live mode, the code debugger, snapshots and the regression tests, from a
compiled simulator. No Verilator, Icarus Verilog or C++ compiler needed.
The 944 NA's DME and, in early access, the BMW E30 325i's and the 911
Carrera 3.2's run too, each on its own simulator in the package.

This repository holds only the releases, the Windows installer and the
user manual. The simulator's source is not published.

## License

Free for personal, non-commercial use; no redistribution or reverse
engineering. See [LICENSE.txt](LICENSE.txt). The packages include no ECU
firmware: you supply your own DME and KLR ROM images, which belong to
their owners (Bosch, Porsche and others) and are not covered by it.
Third-party components are listed in [NOTICE.txt](NOTICE.txt).

## Getting it

Download from the [Releases page](https://github.com/whalenlg/dmeklr-lite/releases):

| Platform | Archive |
|---|---|
| macOS (Apple Silicon) | `dmeklr-lite-<version>-macos-arm64.tar.gz` |
| Linux x86_64: Arch, Ubuntu 22.04 or newer, Debian 12, Fedora, and any other with glibc 2.35+ | `dmeklr-lite-<version>-linux-x86_64.tar.gz` |
| Windows x86_64 | `dmeklr-lite-<version>-windows-x86_64.zip` |

There is one Linux package for every distribution; each release is
tested on a clean Arch Linux and a clean Ubuntu. You need Node.js 18 or
newer, Python (for the annotated listings and the MAPS tabs' graphs), and
ROM images of your own.

## ROM images

The packages ship no ROM images. Put dumps of your DME and KLR EPROMs in
the package's `bin_images/dme` and `bin_images/klr` folders (a `.bin`,
Intel HEX or `.mem`, any name), or load them from the dashboard. Images
are shared in the 944 Turbo ROM thread on carpokes. The best-known KLR
images there are `klr_1267355131.bin` (1986), `Stock1987_951KLR.bin` (1987)
and `89KLR.BIN` (1989). **The 86KLR.BIN file shown is invalid.**
[944 Turbo ROM thread on carpokes](https://carpokes.com/viewtopic.php?t=4424).
When your image is one of the standard ones ('86, '89 and Performance DME;
'86, '87 and '89 KLR) it is recognized by its contents, and its annotated
disassembly (labels and comments) is made from it on your computer. A
1986 DME chip is 4 KB: put a full 8 KB DME image beside it and the package
combines them (see the user manual).

## Other cars

The 944 NA, BMW E30 325i and 911 Carrera 3.2 have no KLR. Put the car's
DME image in `bin_images/dme` under its own name, start its bridge with
`./run_lite.sh --variant <car>` (Windows: `run_lite.cmd --variant <car>`)
and open its page. Or start every car at once with `./run_lite.sh --all`
(Windows: `run_lite.cmd --all`); the header's ▶ car picker moves between
them.

| Car | DME image in `bin_images/dme` | Start | Open |
|---|---|---|---|
| 944 NA | `944NA_Rogue88_28pin.bin` (from [Rogue Tuning](https://roguetuning.com/diy_free_944_tuning_tools)); the stock '86 car's `944NA_077_1267355191_ORIGINAL.bin` (from [CarPokes](https://carpokes.com/viewtopic.php?p=64691#p64691), page 4) | `--variant na` | http://127.0.0.1:8944/?live |
| BMW E30 325i (early access) | `BMW_E30_325i_081.bin` (TunerPro's [`BMW_E30_081.bin`](https://www.tunerpro.net/download/bins/BMW/), renamed; the US car's `BMW_E30_325i_073.bin` from [ecuconnections](https://www.ecuconnections.com/forum/viewtopic.php?t=25547)) | `--variant e30` | http://127.0.0.1:8325/?live |
| 911 Carrera 3.2 (early access) | `911_87USA_082.bin` (from [ecuconnections](https://www.ecuconnections.com/forum/viewtopic.php?t=43444)) | `--variant 911` | http://127.0.0.1:8911/?live |

Each runs beside the 951's, on its own port and in its own browser window.

**Other Porsche and BMW ROM images.** These sites have other images.

> **Not verified.** This project hasn't checked these sites or their images;
> they are listed for information only. Check an image before you rely on it.

* Free: [TunerPro Porsche bins](https://www.tunerpro.net/download/bins/Porsche/),
  [TunerPro forum thread](https://tunerpro.net/forum/viewtopic.php?t=5824),
  [TunerPro BMW bins](https://www.tunerpro.net/download/bins/BMW/),
  [ecuconnections forum](https://www.ecuconnections.com/forum/viewforum.php?f=7)
* Commercial: [ecubin.com](https://www.ecubin.com/),
  [Protomotive OEM binaries](https://www.protomotive.com/wp422/product-category/diy/oem_binaries_for_diy_tuning/)

The [user manual](docs/USER_MANUAL.md) (sections 12-14) has each car's
details.

On Windows, one command (PowerShell, a normal window) installs Node.js and
Python if they are missing, the latest release, and a desktop shortcut:

```powershell
irm https://raw.githubusercontent.com/whalenlg/dmeklr-lite/main/install/install_lite_windows.ps1 | iex
```

The [user manual](docs/USER_MANUAL.md) covers setup on each platform and
how to use the dashboard.

_This repository's files are updated by the release workflow; changes made
here directly are overwritten at the next release._
