# DME + KLR Simulation Debug Console: User Manual

> This manual is for the prebuilt **lite package**.

## Introduction

The 951 Debugger lets you study the Porsche 951 (944 Turbo) engine computers
entirely in software. It runs the real firmware on simulated CPUs, so you
can watch, pause and step through the code as an engine runs.

It has two parts:

* **A simulated engine and car.** A closed-loop model stands in for the
  outside world: AFM air flow, turbo boost, and engine and transmission
  inertia. You can let the model drive, or override any input yourself:
  RPM, throttle, AFM air flow, boost, battery voltage, altitude, the fuel
  quality switch, A/C on or off, and more.
* **The code debugger.** Stop the firmware anywhere, step through it, watch
  and change its memory, and record the run as a log to review.

The debugger knows three standard 951 DME ROM images (1986, 1989, and the
CarPokes Performance DME from 2025) and three KLR images (1986, 1987 and
1989). You can also load your own tuned images, edit them, run them, and
compare them with the standard ones.

Other cars run too:

* the 944 NA's DME, on its own with no KLR ([section 12](#12-the-944-na-no-klr));
* the Porsche 911 Carrera 3.2
  ([section 13](#13-the-porsche-911-carrera-32)) and the BMW
  E30 325i ([section 14](#14-the-bmw-e30-325i)).

The lite package ships with no ROM images. You supply your own dumps
(see [Your own ROM images](#your-own-rom-images-lite-package)). They are
shared in the [944 Turbo ROM thread on carpokes](https://carpokes.com/viewtopic.php?t=4424).

### Terms used in this manual

| Term | Meaning |
|---|---|
| **DME** | The engine computer (Bosch Motronic, an Intel 8051 CPU). It controls fuel, spark and idle |
| **KLR** | The 951's knock and boost computer (an Intel 8048 CPU). It retards the spark on knock and controls boost. The NA, 911 and E30 have no KLR |
| **ROM image** | The contents of a computer's EPROM chip: its firmware. Files are `.bin` (raw bytes), `.hex` (Intel HEX) or `.mem` (the simulator's format, one byte per line) |
| **Setup** | A named pair of ROM images, one DME and one KLR, that run together (on the NA, 911 and E30, a DME image alone) |
| **Bridge** | The small Node.js server (`bridge.mjs`) that `run_lite.sh` starts. It runs the simulator and connects it to the dashboard in your browser |
| **Dashboard** | The web page you work in. It shows logs and the live simulator |
| **Live simulator** | The simulated DME and KLR running now, which you can pause, step and change |
| **Log** | A recording of a run. The dashboard opens the `.dash.log` file of a run |
| **Log replay** | A run that plays a log recorded on a real car into the simulator and compares the results (**ADD REPLAY**, 951 only) |
| **Snapshot** | A saved copy of the whole simulation at one moment, which you can reload later |
| **`DMEKLR_TMP`** | An optional environment variable that names the folder for logs, snapshots and caches. When it is not set, the lite package uses its own `data/` folder. So in the lite package, a path written `$DMEKLR_TMP/dme_klr/...` in this manual normally means `data/dme_klr/...` |
| **AFM, TPS, FQS, ISV, WOT** | Air flow meter, throttle position sensor, fuel quality switch, idle speed valve, wide-open throttle |
| **Closed loop / open loop** | In closed loop the DME trims fuel from the O2 sensor. In open loop it uses its maps alone. |

### How it works

The debug console is a web page. It
shows what the simulated 944 Turbo DME and KLR are doing. You use it in one
of two modes:

| | **Log review** | **Live simulation** |
|---|---|---|
| What you look at | A finished run: a `.dash.log` captured from the live simulator, or from a log replay | The simulator running now, started by `run_lite.sh` |
| What you can do | Play the run back and scrub through it, read RAM, ports and flags, and chart any value against time or RPM | Everything in log review, plus: run, pause and step; set breakpoints on code and on memory; change the engine inputs; save and reload snapshots; swap ROM images |
| What it needs | A browser | The lite package running on your computer |

The two modes meet in [section 7](#7-debugging-a-log-at-a-chosen-time).
You find an interesting moment in a log. Then you bring the simulator back
to that time, so you can set breakpoints and step through the firmware from
there.

### System block diagram

Both ROM images run on cycle-level models of the real CPUs, wired together
as they are in the car. Their inputs come from one of two **stimulus
drivers**. Which one is used depends on whether you go live or replay a log:

- **Live driver**: the controls on the live dashboard, sent through the
  bridge. An input left on **auto** follows the engine, sensor and boost
  models of [Appendix B](#appendix-b-how-the-closed-loop-models-work).
- **FTECH9 log replay driver**: every input read row by row from a log
  recorded on a real car (`dme_klr/replay`). No engine model is used.

```mermaid
flowchart LR
    subgraph STIM["Stimulus Mux"]
        direction TB
        WEB["Live Driver<br/>Dashboard Controls Via Bridge<br/>+ Engine, Sensor And Boost Models"]
        LOG["FTECH9 Log Replay Driver<br/>Recorded Car Log"]
        WEB ~~~ LOG
    end
    MUX{{"Input Select"}}
    STIM --> MUX

    DROM[("DME ROM Image<br/>'86 / '89 / Performance / Custom")]
    KROM[("KLR ROM Image<br/>'86 / '87 / '89 / Custom")]

    DCPU["DME<br/>Intel 8051"]
    KCPU["KLR<br/>Intel 8048"]

    MUX -- "AFM<br/>Battery<br/>Air Temp<br/>Coolant<br/>Altitude<br/>Throttle Switch<br/>Fuel Quality<br/>Reference Sensor<br/>Speed Sensor<br/>O2 Sensor<br/>Cat<br/>AC" --> DCPU
    MUX -- "TPS Angle<br/>TPS Supply<br/>Battery<br/>MAP/Boost<br/>Knock Sensor" --> KCPU
    DROM --> DCPU
    KROM --> KCPU

    DCPU -- "KLR Trigger (Resets KLR)" --> KCPU
    DCPU -- "Spark Command" --> KCPU
    KCPU -- "Full Load (WOT)" --> DCPU

    DCPU --> INJ(["Injectors"])
    DCPU --> ISV(["Idle Speed Valve"])
    DCPU --> REL(["DME Relay"])
    KCPU -- "Spark, Knock Retarded" --> COIL(["Ignition Coil"])
    KCPU -- "Duty Cycle" --> CV(["Boost Control Valve"])
```

The DME computes the spark timing, and the KLR's ignition output drives
the coil. The KLR retards the spark when it hears knock.

In the live simulator the outputs feed back into the engine model: the
injected fuel, the idle air and the boost set the RPM and the sensor
readings for the next revolution.

Contents

- [Introduction](#introduction)
1. [Install](#1-install)
2. [Setting up](#2-setting-up)
3. [The screen](#3-the-screen)
4. [Log review](#4-log-review)
5. [Live simulation](#5-live-simulation)
6. [The code debugger](#6-the-code-debugger)
7. [Debugging a log at a chosen time](#7-debugging-a-log-at-a-chosen-time)
8. [Snapshots](#8-snapshots)
9. [Charts, Timeline and Maps in detail](#9-charts-timeline-and-maps-in-detail)
10. [ROM images](#10-rom-images)
11. [Reference](#11-reference)
12. [The 944 NA (no KLR)](#12-the-944-na-no-klr)
13. [The Porsche 911 Carrera 3.2](#13-the-porsche-911-carrera-32)
14. [The BMW E30 325i](#14-the-bmw-e30-325i)
15. [Credits](#15-credits)
- [Appendix A. Log replays](#appendix-a-log-replays)
- [Appendix B. How the closed-loop models work](#appendix-b-how-the-closed-loop-models-work)
- [Appendix C. DME Schematics](#appendix-c-dme-schematics)
- [Appendix D. Engine model defaults](#appendix-d-engine-model-defaults)

---

## 1. Install

The lite package is the simulator already built, with its own copy of the
dashboard. It runs with no internet connection. It gives you live mode,
the code debugger, snapshots, ROM swapping, the disassembly workbooks and
log replays (951). You do not need Verilator, iverilog,
GTKWave or a C++ compiler.

### Getting the package

There are packages for:

* macOS on Apple Silicon;
* Linux x86_64 with glibc 2.35 or newer (Ubuntu 22.04, Arch, and so on);
* Windows x86_64.

Each package is one archive, named
`dmeklr-lite-<version>-<platform>.tar.gz` (`.zip` for Windows). You can get
it in two ways:

* **A release.** The
  [Releases page](https://github.com/whalenlg/dmeklr-lite/releases) lists
  each version, with the archives under *Assets*. You can also download a
  release from the command line (below).

#### Downloading a release from the command line

The release archives are public, so you do not need a GitHub login.

1. Install **Node.js 18 or newer** from https://nodejs.org (see
   [What you need](#what-you-need)).
2. Run the block for your platform, below. It downloads the latest
   release, unpacks it, installs the Python packages into a virtual
   environment (`.venv`) in the package folder, and starts the simulator.
3. Open **http://127.0.0.1:8951/?live** in a browser
   ([Starting it](#starting-it)).

After the first time, you only need the last line (`./run_lite.sh --all`),
run from the package folder. It starts every car; see
[Starting it](#starting-it).

Each block finds the latest release itself (the `V=` line). To get a
particular release instead, set `V` by hand, for example `V=v1.2.1`. The
[Releases page](https://github.com/whalenlg/dmeklr-lite/releases) lists
them.

| Platform | Archive |
|---|---|
| macOS (Apple Silicon) | `dmeklr-lite-v1.2.1-macos-arm64.tar.gz` |
| Linux x86_64 | `dmeklr-lite-v1.2.1-linux-x86_64.tar.gz` |
| Windows x86_64 | `dmeklr-lite-v1.2.1-windows-x86_64.zip` |

**macOS** (in Terminal):

```sh
V=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/whalenlg/dmeklr-lite/releases/latest) && V=${V##*/} && echo "Latest release: $V"
curl -LO https://github.com/whalenlg/dmeklr-lite/releases/download/$V/dmeklr-lite-$V-macos-arm64.tar.gz
tar -xzf dmeklr-lite-$V-macos-arm64.tar.gz
cd dmeklr-lite-$V-macos-arm64
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
./run_lite.sh --all
```

**Linux:**

```sh
V=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/whalenlg/dmeklr-lite/releases/latest) && V=${V##*/} && echo "Latest release: $V"
curl -LO https://github.com/whalenlg/dmeklr-lite/releases/download/$V/dmeklr-lite-$V-linux-x86_64.tar.gz
tar -xzf dmeklr-lite-$V-linux-x86_64.tar.gz
cd dmeklr-lite-$V-linux-x86_64
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
./run_lite.sh --all
```

**Windows** (in PowerShell: a normal window, not *Run as administrator*).
This one command does everything:

```powershell
irm https://raw.githubusercontent.com/whalenlg/dmeklr-lite/main/install/install_lite_windows.ps1 | iex
```

It:

1. installs Node.js and Python with winget, if they are missing;
2. downloads the latest release and unpacks it in your home folder;
3. makes the package's Python virtual environment;
4. puts a **DME+KLR lite** shortcut on the desktop, which runs
   `run_lite.cmd --all` (every car);
5. starts every car's simulator and opens the dashboard in your browser.

After that, start it with the desktop shortcut. To upgrade, stop the
running version (**Ctrl+C**) and run the same command again. See
[Upgrading to a new version](#upgrading-to-a-new-version).

To install a particular release, or into a particular folder:

1. Download `install/install_lite_windows.ps1`.
2. Run
   `powershell -ExecutionPolicy Bypass -File install_lite_windows.ps1 -Version v1.2.1 -Dir C:\dmeklr`.
   `-Help` lists the options.

To do the same steps by hand, first install Node.js and Python (for
example `winget install OpenJS.NodeJS.LTS` and
`winget install Python.Python.3.12`), open a new PowerShell window, then
run:

```powershell
cd $HOME
$ProgressPreference = 'SilentlyContinue'   # Invoke-WebRequest is very slow without it
$V = (Invoke-RestMethod https://api.github.com/repos/whalenlg/dmeklr-lite/releases/latest).tag_name   # latest release
Invoke-WebRequest https://github.com/whalenlg/dmeklr-lite/releases/download/$V/dmeklr-lite-$V-windows-x86_64.zip -OutFile dmeklr-lite-$V-windows-x86_64.zip
Expand-Archive dmeklr-lite-$V-windows-x86_64.zip -DestinationPath .
cd dmeklr-lite-$V-windows-x86_64
py -m venv .venv; .venv\Scripts\pip install -r requirements.txt
.\run_lite.cmd --all
```

**With the GitHub CLI** (`gh`, from https://cli.github.com), on any
system, this downloads the latest release's archive for one platform:

```sh
gh release download -R whalenlg/dmeklr-lite -p '*macos-arm64*'
```

Use `linux-x86_64` or `windows-x86_64` in place of `macos-arm64` for the
other platforms. For a particular release, put its tag after `download`
(for example `gh release download v1.2.1 ...`).

Notes:

* **Downloaded in the browser** (from the Releases page or Actions):
  1. Unpack the archive. On Windows, right-click the `.zip` and choose
     *Extract All*. macOS may leave a `.tar`; unpack it with `tar -xf`.
  2. Run the `cd`, venv and `run_lite` lines of your platform's block.
* `run_lite.sh` and `run_lite.cmd` use `.venv` by themselves when it is in
  the package folder. You do not need to activate it.
* **Windows on ARM** (for example a Windows VM on an Apple Silicon Mac):
  the x86_64 package runs under Windows' x64 emulation. If `pip install`
  fails there (a package has no ARM64 build), skip the venv. `run_lite.cmd`
  still runs; only the graphs on the MAPS tabs need Python.
* **Debian / Ubuntu:** if `python3 -m venv` says *ensurepip is not
  available*, run `sudo apt install python3-venv`, then repeat the line.

#### Upgrading to a new version

A new version does not replace the one you have. It unpacks into its own
folder (`dmeklr-lite-<version>-<platform>`) **beside** the old one. The
first time you start it, it copies your ROM images, setups, snapshots and
runs over from the old folder. The old folder is not changed, so you can go
back to it.

**Windows**, the short way:

1. Stop the running version: press **Ctrl+C** in its window, or close the
   window.
2. In PowerShell (a normal window, not *Run as administrator*), run the
   same command you installed with:

   ```powershell
   irm https://raw.githubusercontent.com/whalenlg/dmeklr-lite/main/install/install_lite_windows.ps1 | iex
   ```

   It downloads the latest release into your home folder next to the old
   one, makes its venv, copies your images and setups over, points the
   **DME+KLR lite** desktop shortcut at the new version, and starts it.
   If you installed with `-Dir`, pass the same `-Dir` again.
3. From now on, start it with the desktop shortcut as before.

**macOS and Linux:**

1. Stop the running version: press **Ctrl+C** in its terminal.
2. `cd` to the folder that **holds** the old `dmeklr-lite-*` folder. Do
   not `cd` into the old folder itself. If you followed the install steps
   above, this is the folder you ran them in, usually your home folder:

   ```sh
   cd ~          # the folder with dmeklr-lite-v1.2.1-macos-arm64 (or similar) in it
   ls -d dmeklr-lite-*
   ```

3. Run all six lines of your platform's block from
   [Downloading a release from the command line](#downloading-a-release-from-the-command-line)
   again. They download the latest release, unpack it beside the old
   folder, make its venv and start it. On this first start, the terminal
   lists what it copied from the old folder.
4. From now on, start the new version from its own folder:
   `cd dmeklr-lite-<new version>-<platform>`, then `./run_lite.sh --all`. If an
   alias or script of yours starts the old folder, change it.

**Windows, by hand** (the manual PowerShell block above): follow the macOS
steps, starting from the folder that holds the old `dmeklr-lite-*` folder
(the block's `cd $HOME`).

**Downloaded in the browser:**

1. Move the archive into the folder that holds the old `dmeklr-lite-*`
   folder (browsers usually save to Downloads).
2. Unpack it there.
3. Run the `cd`, venv and `run_lite` lines of your platform's block.

**Check that it worked:**

1. Open http://127.0.0.1:8951/?live.
2. Your ROM images and setups should be in the ROM IMAGES row.
3. The file `.upgraded_from` in the new folder names the old folder it
   copied from.

If your images are missing, the new folder was unpacked somewhere other
than beside the old one. Copy them over by naming the old folder (see
[Copying again or from elsewhere](#copying-again-or-from-elsewhere)).

**When you are happy with the new version**, delete the old
`dmeklr-lite-*` folder. Nothing in the new one depends on it.

##### What it copies over

On the new version's first start, `upgrade_lite.mjs` (run by
`run_lite.sh`, `run_lite.cmd` and the Windows installer) finds the newest
older `dmeklr-lite-*` folder beside it. It copies in what you added there:

| From the older folder | What it is |
|---|---|
| `bin_images/dme`, `bin_images/klr` | Your ROM dumps, and `edited/`: the images you saved from the code windows |
| `dme_klr/live/obj/roms/` | `setups.json` (the setups you made with *Add new setup*), images you loaded with LOAD .mem, and edited images not yet saved |
| `data/` | Your snapshots, your own logs and your replay tests. Not copied: the older release's downloaded logs (they belong to that release) and the map-graph cache. Skipped entirely when `DMEKLR_TMP` is set, because then both versions already use that same folder |

Files the new version already has (its README files) are
kept. An edited image that named its base image in the old folder is
pointed at the copy in the new one. The old folder is not changed. The
terminal shows what was copied, and `.upgraded_from` in the new folder
records it.

##### Copying again or from elsewhere

The copy runs only once. To copy again, or from a folder somewhere else,
run one of these from the **new** version's folder:

```sh
node upgrade_lite.mjs --from ~/Downloads/dmeklr-lite-v1.2.1-macos-arm64
node upgrade_lite.mjs --again          # the newest older folder beside it, again
node upgrade_lite.mjs --dry-run        # only list what it would copy
```

A disassembly workbook you edited by hand (in `dme/disassemble` or
`klr/disassemble`) is not copied. The new version makes its workbooks
again from your images, with its own annotations.

Only the new version needs `upgrade_lite.mjs`, so upgrading from v1.2.1
or older works the same way.

### What you need

* **Node.js 18 or newer**, from https://nodejs.org (the installer).
* **Python 3** with pandas, openpyxl, matplotlib and numpy. These draw the
  graphs on the MAPS tabs and rebuild listings from edited workbooks. The
  install lines above put them in `.venv`.
* **bash**, only to rebuild listings from edited workbooks (on Windows,
  Git Bash or MSYS2). Without it, the listings that come with the package
  are used.

### Starting it

1. Open a terminal in the package folder.
2. Start the bridges for every car:

   ```sh
   ./run_lite.sh --all    # Windows: run_lite.cmd --all
   ```

   This starts the 951 on port 8951, the 944 NA on 8944, the 911 on 8911
   and the E30 on 8325. Each car needs its DME image in `bin_images/dme`
   (see [The other cars](#the-other-cars)). To start the 951 alone, leave
   out `--all` (on Windows you can also double-click `run_lite.cmd`).
3. Open **http://127.0.0.1:8951/?live** in a browser. The dashboard comes
   from the package and connects in live mode. Use the **▶ car picker** in
   the header to switch to another car.
4. To stop, press **Ctrl+C** in the terminal. It stops every car.

On macOS, `run_lite.sh` clears the "downloaded from the internet" flag on
the package folder, so that macOS lets the unsigned simulator run.

**Where files go.** Snapshots, captured logs, replay logs and the
map-graph cache go to the `data/` folder in the package. If the
environment variable `DMEKLR_TMP` is set, the package uses that folder **in place
of** `data/`. To keep it on its own `data/` folder, either remove the `DMEKLR_TMP` line from your shell profile and
open a new terminal, or start it with `env -u DMEKLR_TMP ./run_lite.sh`.
The package's `README.txt` has the same steps.

#### The other cars

The 944 NA, the BMW E30 325i and the 911 Carrera 3.2 each have their own
simulator in the package. Each car's bridge listens on its own port:

| Car | DME image in `bin_images/dme` | Start one car (Windows: `run_lite.cmd ...`) | Open |
|---|---|---|---|
| 951 | your 951 DME and KLR dumps (see [section 10](#10-rom-images)) | `./run_lite.sh` | **http://127.0.0.1:8951/?live** |
| 944 NA | `944NA_Rogue88_28pin.bin` (or `.mem`; from [Rogue Tuning](https://roguetuning.com/diy_free_944_tuning_tools)). The stock '86 car is `944NA_077_1267355191_ORIGINAL.bin`, from [CarPokes](https://carpokes.com/viewtopic.php?p=64691#p64691) (page 4 of the thread); see [The stock '86 image (077)](#the-stock-86-image-077) | `./run_lite.sh --variant na` | **http://127.0.0.1:8944/?live** |
| BMW E30 325i | `BMW_E30_325i_081.bin`, the European car. It is TunerPro's [`BMW_E30_081.bin`](https://www.tunerpro.net/download/bins/BMW/), renamed. The US car is `BMW_E30_325i_073`, from [ecuconnections](https://www.ecuconnections.com/forum/viewtopic.php?t=25547) | `./run_lite.sh --variant e30` | **http://127.0.0.1:8325/?live** |
| 911 Carrera 3.2 | `911_87USA_082.bin`, from [ecuconnections](https://www.ecuconnections.com/forum/viewtopic.php?t=43444) (the 24-pin chip: `911_84USA_24pin`) | `./run_lite.sh --variant 911` | **http://127.0.0.1:8911/?live** |

The NA, E30 and 911 images are known by their **file names**, not their
contents, so use exactly these names.

To run these cars:

1. Put each car's DME image in `bin_images/dme` under the name in the
   table.
2. Start the cars, in either of two ways:
   * **Every car at once, in one terminal:**

     ```sh
     ./run_lite.sh --all          # Windows: run_lite.cmd --all
     ```

     This starts all four bridges on their own ports: 951 on 8951, 944 NA
     on 8944, 911 on 8911 and E30 on 8325. Each line of output starts
     with its car's name, and **Ctrl+C** stops them all. Do not pass
     `--port` or `--variant` with `--all`.
   * **One car at a time:** start each car in its own terminal with the
     command in the table.
3. Open the car's address from the table. The header names the car, for
   example **PORSCHE 911 CARRERA 3.2 DME**.
4. To switch cars, use the **▶ car picker** in the header (its first ▶ arrow).
   It lists the cars whose bridges are running and moves the page to the
   one you pick.

Each car has its own page, snapshots, captures and logs. Sections
[12](#12-the-944-na-no-klr),
[13](#13-the-porsche-911-carrera-32) and
[14](#14-the-bmw-e30-325i) cover each one.

---

## 2. Setting up

![Setup: browser, Node server and live simulator](manual/setup-overview.png)

Live mode has three parts, all on your computer:

* The **browser** shows the dashboard.
* The **bridge** (`bridge.mjs`, a small Node.js server) passes the
  dashboard's commands, ROM loads and snapshot requests to the simulator.
  It streams everything the simulator prints back to the page, and it
  serves the disassembly listings and the map graphs.
* The **live simulator** (`dme_klr_live`) is the Verilator model of the DME
  and KLR, with the closed-loop engine model.

Log review needs only the browser.

### The dashboard

With `run_lite.sh` running, open **http://127.0.0.1:8951/?live**. That is
all you need.

For log review alone, you need only a browser: everything the page does
with a log happens in the browser.

For safety, the bridge listens only on 127.0.0.1 (your own computer). It
answers only pages from `localhost`, `127.0.0.1` or `whalenlg.github.io`
(this project's site).

### Making logs to review

There are two ways to make a log:

* **Capture a live run.** **💾 CAPTURE LOG** on the live page saves the run
  so far ([Capturing a log](#capturing-a-log)). This works for every car.
* **Replay a log from your own car** (951 only), below.

**Where the logs go.** Each setup writes into its own folder, so runs on
different setups never overwrite each other. The folder is named after the
setup:

| Setup | Log folder (under `data/dme_klr/`) |
|---|---|
| The default 1989 images | `1989_stock` |
| The 1986 pair | `1986_stock` |
| The CarPokes Performance pair | `CarPokes_performance` |
| A setup you saved | its name, for example `My_tune` for *My tune* |
| Any other DME and KLR pair | the two image names, `<dme>+<klr>`, for example `28PIN_DME_PERFORMANCE+87KLR_951` |

In a folder name, any character other than letters, digits and `_ . + -`
becomes `_`. The other cars' logs go under their own folders:
`data/dme_na/<image>`, `data/dme_911/<image>` and `data/dme_e30/<image>`.

#### LOG REPLAYS: replaying your own car's logs

This works on the 951 only. A log replay plays a log you recorded on your
car into the simulator, row by row, on your car's own ROM images. It
compares the simulator's ignition, KLR retard, injector pulse, dwell and ISV
duty with the values the log recorded.

With `run_lite.sh` running, open the 951's page and press **LOG REPLAYS ▸**.
The button is in the header, and also in the **LOAD LOG** window.

**To add a replay,** press **＋ ADD REPLAY…** and fill in:

1. the log you recorded (an ftech9 .xlsx);
2. your car's DME and KLR images (files, or a setup from the list);
3. the injector size (cc/min at 3 bar) and the fuel pressure regulator's
   rating (bar);
4. the part of the log to replay.

**To run it,** tick it and press **START RUN**. A bar shows its simulated
time against its length. The simulator runs about 100 simulated ms per
second, so a 60 s window, with its 3 s warm-up, takes about 10 minutes. You
can close the window: the run goes on, and the button shows its percentage.
**STOP RUN** stops it.

The result is **PASS** when every channel matches on at least 90% of the
rows, or **WARN** naming the ones that don't. The log, the report
(`<name>.report.txt`) and the rows that missed (`<name>.mismatches.csv`) go
in `data/dme_klr/1989_stock/v_dash_logs/`, whichever images the replay uses.
**LOAD LOG** shows the logged values beside the simulated ones.

The replay, its log and your images are kept in `data/replay_tests/<name>/`,
on this computer only. The **✕** beside a replay removes it.

From a terminal in the package folder:

```sh
python3 dme_klr/replay/add_replay_test.py --help   # add one
python3 run_tests.py --list                        # the replays you added
python3 run_tests.py replay_<name>                 # run one
```

Replays use at most 75% of the CPU cores, so the computer stays usable. To
use a different share, set `DMEKLR_CORE_PCT` (1 to 100) in the bridge's
environment.

#### What a log records

Every log (the full `.log` and the `.dash.log`) starts with a header line
that says what made it:

    LOG: [HEADER] format=2 version=v1.2.1 commit=<hash> sim=verilator dme=<rom> klr=<rom>

| Field | Meaning |
|---|---|
| `format` | The log format: the shape of the lines the tools read |
| `version`, `commit` | The software version and git commit that made it |
| `sim` | The simulator: Verilator or iverilog |
| `dme`, `klr` | The ROM images |

In a `.dash.log`, the ROM lines follow with each image's content hash
(`DME: [ROM] <file> sha=<hash>`). The dashboard shows the software and
simulator in the header beside the ROMs, and uses the ROM lines to fetch
the right map graphs.

**Older logs.** A log in an older format, or from before the header was
added (format 1), still loads. The header then shows a ⚠ **OLD LOG
FORMAT** note, and `validate_dash_log.py`, `check_capture_log.py` and
`compare_sim_logs.py` warn the same way. When the bridge starts, it brings
the logs in `$DMEKLR_TMP/dme_klr` up to date: a log with no header gets one,
with `version=unknown` (the log never said) and
`upgraded=<the version that added it>`. To do this by hand, or for logs
somewhere else, run
`python3 dme_klr/log_format.py upgrade [<log or folder> ...]`
(`--dry-run` lists what it would change).

---

## 3. The screen

![Log review: DME OVERVIEW](manual/log-overview.png)

* **Header.** The file name, the ROM images the log names, the count of
  STATUS and PHASE records, the **LIVE** button (connect to or leave the
  simulator), **LOG REPLAYS ▸** (951 only: replay your car's logs, section 2),
  **LOAD LOG**, **MANUAL ↗**, which opens this manual in a new tab, and
  **TUTORIAL VIDEOS ↗**, which opens the tutorial videos page in
  a new tab.
* **Tab rows.** Row 1 holds the DME tabs and row 2 the KLR tabs. Row 3
  holds **TIMELINE**, which shows the DME and KLR together.
  * Each CPU's row starts with **OVERVIEW**, **CODE** and **PERF**.
  * **CODE** (the code debugger) works only in live mode. It is greyed out
    in log review.
  * **PERF** shows the time spent in each routine (see
    [Performance](#performance-time-in-each-routine)). It is greyed out for
    a log that has no routine profile.
  * In live mode, every tab opens in its own window (**↗**).
* **Scrubber** (log review only). The scrubber is the time slider under the
  tabs. It stays at the top of the page as you scroll.
  * The DME tabs step through the DME snapshots.
  * The KLR tabs (OVERVIEW, PORTS, IRAM, CHARTS, RPM CHARTS, PHASE, DIAG)
    have their own blue KLR scrubber, which steps through KLR events.
  * KLR MAPS and KLR RPM MAPS follow the DME scrubber.

### The tabs

| Tab | Shows |
|---|---|
| **DME OVERVIEW** | Tiles for engine speed, fuel pulse, dwell, lambda correction, acceleration enrichment, AFM, TPS state, coolant, air temperature, battery, load index, ISV step, estimated AFR, ICV PWM and the overload timer. Each tile shows the run's minimum and maximum. Below the tiles are the key registers (including the FQS and altitude plug ADC inputs) and the control flags. The flags start with CODE_PLUG (the T0 pin, the region code plug). Hover a flag for its description |
| **DME PORTS** | P1, P2 and P3, pin by pin. Each port's box is headed by its value in hex and binary (a dimmed `0x--` when the log has no port values; hover a cut-off heading for its full text). Only some snapshots carry the port values, so the last values are held between them |
| **DME IRAM** | All 128 bytes of internal RAM, colour-coded by group, with sub-tabs (ADC, fuel/load, ignition, lambda, flags, RPM/crank, enrich/ISV). Hover a byte for its name and meaning. On **ENRICH/ISV** the ISV's high/low byte pairs are one 16-bit row each (hex, decimal and both bytes in binary): ISV on-time `41h:42h`, ISV off-time `45h:44h` and the ISV integral `7Eh:7Dh` |
| **DME CHARTS** | RPM, load index, AFM, TPS, injector pulse, lambda correction, ignition advance and its target, ISV, ICV duty, dwell, coolant, FQS and the overload timer against time |
| **DME RPM CHARTS** | The same series as scatter plots against engine speed |
| **DME PHASE** | The DME's `[PHASE]` events (resets, sync, mode changes) as a list |
| **DME DIAG** | The diagnostic stream the DME would send (`send_diag_p2` pages), as a table and a chart |
| **DME MAPS / DME RPM MAPS** | Every numbered map and directly addressed table lookup the firmware made, against time or against RPM (section 9) |
| **KLR OVERVIEW** | KLR state and the boost-control view (target boost from the map compared with the measured value). Below them are the key boost and knock registers (MAP, PID terms, CV duty, knock integrator and thresholds, per-cylinder retard, blink codes) and the control flags (hover a register or flag for its description). **CYL** beside a retard or knock threshold is the cylinder whose value is there now: the KLR moves these values along one address at every firing, so it changes with each one. KLR IRAM shows it too. Pause to see an exact moment. There is no **CYL** in the instant the KLR is moving the values, or in older logs |
| **KLR PORTS / KLR IRAM** | The 8048's ports and its 64 bytes of RAM |
| **KLR CHARTS / KLR RPM CHARTS** | Knock retard, coil pulse, knock output and count, boost, full load and more, against time or RPM |
| **KLR PHASE / KLR DIAG** | KLR events and diagnostics. The events include each knock detected (`KNOCK_DETECTED`, the knock output pulsing low) and its cylinder, the ignition retard it adds to that cylinder in degrees, with all four cylinders' retard (`KNOCK_RETARD added`, then `cleared` once every cylinder is back to 0; one `KNOCK_RETARD forced` when the KLR retards without a knock, as with a bad knock sensor), and each change of the boost taken off for knock in psi (`BOOST_CUT`) |
| **KLR MAPS / KLR RPM MAPS** | The KLR's boost, cycling-valve, PID-gain and RPM tables |
| **TIMELINE** | DME and KLR on one time axis, plus your own picks of any RAM byte, bit or map (section 9) |

![DME PORTS: the three port boxes aligned, with each port's value in its heading](manual/log-dme-ports.png)

![DME IRAM, ENRICH/ISV: the ISV on-time, off-time and integral as 16-bit rows](manual/log-dme-iram-enrich-isv.png)

---

## 4. Log review

### Opening a log

Press **LOAD LOG ▲**. The dialog also opens by itself when no log is
loaded. Open a log in any of three ways. Each one loads the log straight
away.

**1. From the logs list.** With the bridge running, the dialog
lists every `.dash.log` you made, from each setup's folder
(`$DMEKLR_TMP/dme_klr/<setup>/`: `1989_stock`, `1986_stock`,
`CarPokes_performance`, …). It lists the logs of every car whose bridge is
running, whichever car's page you are on. Click a row to open that log.

* **Verilator** runs (in `v_dash_logs`: log replays) are blue.
  **iverilog** runs (in `dash_logs`) are orange. **Live** logs, the captures from live mode
  ([Capturing a log](#capturing-a-log), in `<setup>/live_dash_logs`), are
  purple.
* The **Car** column names the car, and the **ROM** column the setup folder each log came from. **older**
  marks logs from before the per-setup folders.
* To narrow the list, type in the **filter** box. Every word must match the
  log's name, car, simulator or setup folder. For example, `idle live 1986_stock`
  finds the live captures on the 1986 images with *idle* in their name.
* **Include Verilator logs**, **Include iverilog logs** and **Include Live
  logs** show or hide each kind. All three are ticked each time the dialog
  opens.

  ![LOAD LOG listing a capture as a Live log](manual/load-log-live.png)

* Click a column heading (**Test**, **Car**, **Simulator**, **ROM**,
  **Modified**, **Size**) to sort by it. Click it again to reverse the order. The list
  starts with the newest first.
* Without the bridge, the dialog shows how to start it in place of the
  list.

**2. BROWSE…** opens your computer's file dialog. Browsers cannot choose
the folder it starts in, but it opens in the last folder you used. So once
you have browsed to `v_dash_logs`, it usually opens there again.

**3. Drag and drop** a `.dash.log` onto the dialog.

![Load log dialog](manual/load-log-modal.png)

Only `.dash.log` files load. The file dialog can filter only on the last
part of a name, so it shows every `.log` file; any other file you pick or
drop is refused with a red note. The header then shows the file name. For a
log from the list it also shows the folder and simulator, for example
`89/v_dash_logs/warm_idle_5s.dash.log (Verilator)`.

The page opens at the **end** of the run, so you can scrub back from
there. Combined DME+KLR logs, DME-only logs and older formats all load the
same way.

**From a URL.** Add `?log=<url>` to the page address to open a log from a
URL. Any URL the browser may fetch works. A log on another server
needs that server to allow cross-origin requests (CORS).

Loading a log while you are connected to the simulator leaves live mode.
The simulator is paused and keeps its state; press **LIVE** to reconnect.

#### Comparing two logs

![COMPARE LOGS: an iverilog and a Verilator run of warm_idle_5s](manual/compare-logs.png)

**COMPARE LOGS** shows how two runs of a test differ, field by field.

1. In the **LOAD LOG** window, press **COMPARE LOGS**. A window opens with
   two lists of logs, **A** and **B**. Each has its own
   **filter** box, and you can sort each by clicking a column heading
   (**Test**, **Simulator**, **ROM**, **Modified**).
2. Pick a log in each list. Picking a log on one side also picks the same
   test's log from the other simulator on the other side, if there is one.
3. Press **COMPARE**. The bridge runs `compare_sim_logs.py` on the two logs,
   with A as the iverilog side and B as the Verilator side.

The window then shows:

* the verdict (**MATCH**, **NEAR-MATCH**, **NOTE**, **DIFF** or **ERROR**)
  and the issues found;
* a chart over time for each `[STATUS]` and `[DS]` field. A tab for each
  CPU says how many of its fields differ.

Controls:

| Control | Does |
|---|---|
| **A AND B** | Plots both logs' values |
| **B − A** | Plots their difference, with the rows where the difference counts shaded |
| **Only fields that differ** | Hides the other fields (ticked at the start) |
| **filter fields** | Narrows the charts by name. All charts share one time axis and one hover line |
| **SWAP A ⇄ B** | Swaps the two logs |
| **OPEN A** / **OPEN B** | Opens that log in the dashboard |
| **CLOSE ✕** (or **Esc**) | Goes back to **LOAD LOG** |

### Moving through the run

| Control | Does |
|---|---|
| **▶ PLAY / ⏸ PAUSE** | Steps through the snapshots at the chosen speed (0.2× to 10×, or MAX) |
| **◀ / ▶** | One snapshot back or forward |
| **⏮** | Back to the start |
| Slider | Drag to any snapshot |
| `t=… ms` and `n/N` | The time of the snapshot shown and its index |

Every tab shows the run at the scrubber's time. The charts draw a cursor line
there, and **clicking a chart moves the scrubber** to that time. That is the
quickest way to get from "something odd happens here" to the RAM and flags at
that moment.

![DME CHARTS](manual/log-dme-charts.png)

### Finding the moment to debug

Log review is usually the first step of a debug session:

1. Open the log and look at **DME CHARTS**, **KLR CHARTS** or **TIMELINE**.
2. Drag across the region of interest to zoom in (section 9). Click the event
   to put the scrubber on it.
3. Check **DME IRAM** / **KLR IRAM** and the flags there. Note the time from
   the scrubber (`t=… ms`) and the RAM locations involved.
4. To see *which code* produced it, take that time to the simulator
   ([section 7](#7-debugging-a-log-at-a-chosen-time)).

---

## 5. Live simulation

### Connecting

Start `run_lite.sh` (section 1), then do one of these:

* press **LIVE ○** in the header, or **LIVE SIM** in the load-log dialog
* open the page with `?live`, or `?live=<bridge url>` for a bridge on
  another port

While connected, the button reads **● LIVE** and `?live` stays in the
address bar, so reloading the page reconnects. When you connect, the bridge
sends the run so far, so the charts are complete even if you open the page
late. If the bridge is not running, you see **● OFFLINE** and a red note
that tells you how to start it.

When more than one car's bridge is running (for example after
`./run_lite.sh --all`), the **▶ car picker** in the header switches the
page to another running car.

> **Note:** Page load errors have been observed in this version. Reloading
> the page resolves the issue and updates to the current running state.

**Too many windows.** A browser keeps at most 6 connections open to one
bridge, and each dashboard tab or window (the main page and every ↗ window)
uses one. With too many open, **RUN** or **PAUSE** in a tab waits for a
connection that never comes free. After 4 s without an answer, the page
tells you. Close the other dashboard tabs and windows, then reload.

![Live mode main page](manual/live-main.png)

### The main page

**Run bar**

| Control | Does |
|---|---|
| **● RUNNING / PAUSED / OFFLINE**, `t=… ms` | Sim state and simulated time. While running it also shows the speed, about 20 simulated ms per second (roughly 50× slower than real time) |
| `stopped: …` | Why it stopped: `start`, `pause`, `until`, `step`, a breakpoint (with its condition and the value it saw) or a warning |
| **▶ RUN / ⏸ PAUSE** | Free-run and stop |
| **↺ RESTART** | Kill the sim and start again at t=0 on the loaded ROM images. Breakpoints (with their conditions) stay set |
| **RESOLUTION** *ms* | How often, in simulated time, the simulator sends the values behind the live stats and charts: 1 to 10000 ms (normally 100 ms until you change it). Type a value and press **Enter** (or click away); **Esc** cancels. A smaller value gives finer charts, but slows the simulator and keeps less history. The setting stays through restarts and snapshot loads. It is greyed out on a simulator built before this setting existed: rebuild it (`./build_live.sh`) |
| *name* **💾 CAPTURE LOG** | Save the run so far as a log (`<rom>/live_dash_logs/<name>.dash.log`, listed in **LOAD LOG** as **Live**), with basic checks on it (see [Capturing a log](#capturing-a-log)). Works when paused, greyed out while running. Pressed at t=0 it arms the capture, which saves by itself the next time the sim stops |
| **✕ DISCONNECT** | Leave live mode. The sim keeps running in the bridge |

Step, RUN TO and breakpoints are in the **DME CODE** and **KLR CODE** windows
(section 6).

#### Capturing a log

![A capture with its checks under the run bar](manual/live-capture-log.png)

**💾 CAPTURE LOG** saves the live run as a log you can review later.

1. Pause the simulator. (The button is greyed out while it runs.)
2. Type a name in the box beside the button, or leave it empty for
   `live_<date>-<time>`. A name already used gets `-2`, `-3`, …
3. Press **💾 CAPTURE LOG**.

The capture holds everything the simulator has sent since t=0 (or since the
snapshot it was loaded from). It goes in the setup's folder:

* `$DMEKLR_TMP/dme_klr/<setup>/live_dash_logs/<name>.dash.log`, the log;
* `<name>.log.gz` beside it, with every line the simulator printed.

**Arming a capture.** If you press the button at t=0, before anything has
run, it **arms** the capture instead. The run bar shows
**● ARMED: <name>** (**✕** cancels it). The log from t=0 is then saved by
itself the next time the simulator stops: on a PAUSE, a breakpoint, RUN TO
or a full history. It stays armed through a RESTART.

![CAPTURE LOG armed at t=0](manual/live-capture-armed.png)

**LOAD LOG** lists captures as **Live** logs (purple), and they open like any
other log. A live run has no expected values, so a capture gets only
basic checks: both ROMs named, DME and KLR snapshots present and well formed,
time only going forward with no gaps, RPM, injector pulse and ADC bytes in
range, the battery ADC converting, the main relay held low after sync,
ignition pulsing while the engine turns, and no unimplemented KLR opcode.
The 944 NA, 911 and E30 have no KLR, so its ROM, snapshot and ignition checks
are left out there.
The result shows under the run bar as **PASS**, **WARN** or **FAIL** with each
check (a `[WARN]` line, a DEADLOCK or repeated WATCHDOG STALLED is a warning).
The same checks from a terminal:
`python3 dme_klr/check_capture_log.py <name> <file>.dash.log`.

A capture that would leave less than 1 GB free on the disk is refused, and a
write that fails part way removes the half-written files, so **LOAD LOG**
never lists a cut-off capture.

![HISTORY FULL: the sim paused with the whole run still held](manual/live-history-full.png)

**When the history is full.** The bridge holds the last 500,000 lines of
the run: about 22 simulated minutes at idle, and less at high RPM. That is
the most a capture can hold. When it fills, the bridge pauses the simulator
and a **HISTORY FULL · PAUSED** box offers two choices:

* **💾 CAPTURE LOG** saves the whole run from t=0 before any of it is lost.
* **▶ CONTINUE (EARLIEST DATA LOST)** runs on and drops the oldest half of
  the history. A capture made after that warns that its start is missing.

The next time the history fills, the simulator pauses again.

**ROM IMAGES**: the image in each EPROM and the disassembly workbook its
listing comes from. See [section 10](#10-rom-images).

**SNAPSHOTS**: save, list and reload whole-model snapshots. See sections
[7](#7-debugging-a-log-at-a-chosen-time) and [8](#8-snapshots).

**SIM INPUTS**: the engine model's inputs. The engine runs on the closed-loop
model. The throttle is the input. On the 951, the turbo, the throttle and the engine
set the air flow and the boost (see [Turbo Loop Control](#turbo-loop-control)),
and RPM comes out of the torque balance. On the other cars the AFM follows the
throttle about 250 ms later.

| Input | Drives | Notes |
|---|---|---|
| THROTTLE (TPS) | Throttle command | 0x28 idle, 0x72 ≈ 3000 rpm, 0xD8 ≈ 6400 rpm |
| RPM | Engine speed | **auto** = the torque-balance model. Untick it to pin a value. At start (and after **↺ RESTART**), the engine always ramps from 0 to 840 rpm over the first simulated second, even with RPM pinned, so the DME sees a real cranking speed. It then holds 840 rpm until the firmware reports EngineSync |
| AFM (ch0) | DME ADC ch0 | **auto** is the air the engine pumps. On the other cars, and with Turbo Loop Control off, it follows the throttle about 250 ms later |
| BOOST MAP (KLR ch4) | KLR MAP ADC | **auto** = MAP model. Pinned values are capped at 0xF5 (≈ +16 psi) because the KLR adds 10 and anything higher wraps to vacuum |
| Turbo Loop Control | Boost, air flow and the O2 sensor's delay | 951 only, **ON** by default. See [Turbo Loop Control](#turbo-loop-control) |
| BOOST CONTROLLER | The boost controller's target, in psi | Only for a setup with a boost controller, with Turbo Loop Control on. From the setup's wastegate spring to 30 psi |
| FQS (ch7) | Fuel-quality switch position 0-7 | Also scales the model's fuel energy |
| COOLANT, AIR TEMP, BATTERY | DME ADC ch3, ch2, ch1 | Raw bytes. COOLANT and AIR TEMP also show the °C the DME reads from the byte, and run cold on the left, hot on the right (the NTC's byte rises as it gets colder, so the byte falls left to right). The hints give the common values |
| AC (T1) | AC compressor load | The ISV should catch it |
| REGION (ch4 + T0) | **US / Japan** or **RoW**, each with a checkbox | Sets the altitude / region plug byte (DME ADC ch4) and the code plug (T0 / P3.4) together. **US / Japan**: ch4 0xF8, the altitude switch open; tick **CA/Japan** to close the code plug (T0 = 1) and **above 1000 m** to close the altitude switch (ch4 0x00). **RoW**: the 1.8k RoW plug, ch4 0x99; tick **Switzerland/Sweden** to close the code plug. The line under it gives ch4, T0, the flag bits, lambda on or off and the map set. See [Region and altitude settings](#region-and-altitude-settings). The code plug is kept across a RESTART |
| O2 SENSOR | DME P1.6/P1.7 (the O2 comparator outputs) | **auto** follows the model's mixture. LEAN, CROSS and RICH pin the sensor there |
| KNOCK (KLR) | KLR knock sensor | Tick the cylinders to knock in the **CYL 1 2 3 4** boxes (all four by default). **×N KNOCKS** gives N knocks on each ticked cylinder, one per engine cycle (two revolutions), counting down as it goes: cylinder 1 alone and 1 knock is one knock on cylinder 1; cylinders 2 and 3 and 2 knocks is two on each. **CONTINUOUS** knocks every firing of the ticked cylinders until **STOP**. Each knock is a drop over that cylinder's knock window (teeth 1–31 or 67–97 after TDC). The cylinders are numbered as the KLR CHARTS cylinder charts number them (from the sim's first revolution: there is no cylinder-1 signal, so 1/4 and 3/2 may be swapped against a real engine, but they match the charts). The engine has to be turning |

A slider sends its value when you let go. Ticking **auto** hands the input
back to the model.

#### Turbo Loop Control

The 951's simulator models the turbo, the wastegate, the throttle and the
engine's air as one loop:

* The turbo makes its boost for the engine speed and throttle. It spools
  faster as more air flows.
* The wastegate caps the boost. With the stock cycling valve, it opens at the
  wastegate spring's pressure plus what the KLR's cycling valve adds. With a
  boost controller, it opens at the controller's target. With neither, it opens
  at the spring's pressure.
* The throttle and the engine set the manifold pressure, which the KLR's MAP
  sensor reads. The AFM reads the air that flows. So boost reaches the DME's
  fuel, the engine's torque and the O2 sensor.

![BOOST MAP, Turbo Loop Control and BOOST CONTROLLER in SIM INPUTS](manual/live-turbo-loop.png)

The **Turbo Loop Control** button in SIM INPUTS turns the loop on and off. It is
**ON** when the simulator starts, and **↺ RESTART** keeps your choice. With it
**OFF**, the boost is the KLR's own boost table (the boost it aims for), and the
AFM follows the throttle.

The line under the button names the turbo and the boost hardware in use. They
come from the setup; change them there (see [Setups](#setups)). If the setup has
a boost controller, the **BOOST CONTROLLER** slider changes its target while
the simulator runs.

> **Note:** Turning the loop off and on again puts the boost controller at the
> wastegate spring's pressure. Move the slider to set the target again.

A BOOST MAP or AFM value you pin (**auto** unticked) overrides the loop. To see
the loop at work, open **TIMELINE**: its **BOOST (PSI)** graph shows the
**Turbo Output Boost** (what the turbo could make), the **wastegate limit** and
the **boost after wastegate**.
[Appendix B](#appendix-b-how-the-closed-loop-models-work) describes the model.

#### <a id="region-and-altitude-settings"></a>Region and altitude settings

The REGION control sets two inputs. DME ADC ch4 is the altitude switch, or in
its place the 1.8k RoW region plug, on a 1k pull-up to 5V. The ROM looks it
up in the table at 1296h (0x1BD0) and writes two flag bits: 25h.7 (high
altitude) and 25h.6 (REGION_CODE). 20h.7 (LAMBDA_ENABLE) is the inverse of
25h.6 (0x1BE7).

| ch4 (14h) | Volts | Hardware | High altitude (25h.7) | REGION_CODE (25h.6) | LAMBDA_ENABLE (20h.7) |
|---|---|---|---|---|---|
| 0x00 to 0x2D (0x00) | 0 to 0.88 V | US altitude switch closed, above about 1000 m | 1 | 0 | 1 |
| 0x2E to 0x7F | 0.90 to 2.49 V | (no real car: RoW and high altitude) | 1 | 1 | 0 |
| 0x80 to 0xC7 (0x99) | 2.51 to 3.90 V | RoW region plug, 1.8k (about 3.2 V) | 0 | 1 | 0 |
| 0xC8 to 0xFF (0xF8) | 3.92 to 5.0 V | US altitude switch open | 0 | 0 | 1 |

The plug replaces the altitude switch, so a RoW car never reads high
altitude. The code plug (T0 / P3.4) then splits each region in two.
It is not a catalytic converter switch: closed-loop lambda follows 25h.6
alone, so a California/Japan car runs its O2 sensor just as a US car does.

| Region (REGION control) | ch4 | 25h.6 | Code plug (T0) | Lambda | Maps |
|---|---|---|---|---|---|
| US (**US / Japan**) | 0xF8 (0x00 at altitude) | 0 | 0 (open) | closed loop | base; lambda steps 62/63/64 (0x1D15) |
| California/Japan (**US / Japan**, **CA/Japan** ticked) | 0xF8 (0x00 at altitude) | 0 | 1 (closed) | closed loop | base; lambda steps 65/66/67 (only 67 differs from 64) |
| RoW (**RoW**) | 0x99 | 1 | 0 (open) | off | +1 (variant_map_select, 0x1FF2) |
| Switzerland/Sweden (**RoW**, **Switzerland/Sweden** ticked) | 0x99 | 1 | 1 (closed) | off | +3 |

The +1 / +3 map sets cover idle, WOT and part-throttle timing, warmup and
acceleration enrichment, WOT and part-throttle fuel and the ISV target load.
The +2 maps are the cold-start maps, picked by 25h.4 / 25h.5 (set below
15 °C at cranking, only when lambda is on); in the 89, 88S and Performance
images T0 plays no part in that. The 1986 DME image differs: it has no
LAMBDA_ENABLE bit (its closed-loop code tests REGION_CODE directly, so the
20h.7 column does not apply), its variant_map_select adds 2×T0 + REGION_CODE
for every region, and T0 alone picks lambda maps 62-64 or 65-67.

**SIM WARNINGS**: any `[WARN]`, `WARNING` or `ERROR` line from the model,
newest first. A 📷 beside a warning means a snapshot was saved there. Click it
to restart the sim from that moment. **✕** hides the box until the next
warning.

**LIVE STATS**: tiles for RPM, injector pulse (with duty, `HELD OPEN`,
`CUT`, `REV LIMIT`), fuel command, AFM, TPS, load, boost, DME spark interval,
KLR ignition pulse and the overload timer, each with its min and max. A tile
turns red on a fault condition. **CHARTS** shows or hides a chart of each
one, and the charts zoom like any other (section 9).

### Pop-out windows

In live mode each tab button (marked **↗**) opens that tab in a **window of
its own** instead of below the header. You can arrange the overview, charts,
timeline and both code debuggers across your screens while the sim runs.

* Allow pop-ups for the page. If the browser blocks one, the page tells you.
* The windows share the page's single connection to the bridge, so they
  all show the same run.
* Each window has its own scrubber under the title bar, with a **FOLLOW**
  checkbox at its right.
  * **FOLLOW ticked** (the default): the window keeps its scrubber and chart
    cursor on the newest data.
  * **Held:** untick FOLLOW, move the window's scrubber, play it back, or
    click a point on one of its charts. That window then stays at that
    time while the simulator and the other windows run on. Its title says
    `held at t=… ms`. Tick FOLLOW again to jump back to the newest data.
* Clicking a tab button again brings its window to the front. Closing the main
  page closes them all. A window that hits an error shows it there, with
  **TRY AGAIN**, and the rest keep working.
* Chart windows redraw at most every 2 seconds while the sim runs, so a long
  run stays responsive.
* Live mode keeps about the last ten simulated minutes, and older data is
  dropped as the run goes on.

![DME CHARTS in its own window](manual/live-dme-charts-window.png)

### Changing memory and flags

In live mode the **DME IRAM** and **KLR IRAM** windows are editable: click a
byte, a row or a flag to open an editor for it.

* **DME IRAM**: any cell of **ALL**, any row of the sub-tabs (on
  **ENRICH/ISV** a 16-bit row edits both of its bytes at once), and any bit
  on **FLAGS**, which edits that one flag (0 or 1).
* **KLR IRAM**: any byte of **RAM GRID** and any card of **KNOWN**.

The editor shows the address, its name and meaning, and the **CURRENT** value
the sim holds (its newest snapshot, even when the window is held at an
earlier time). Type the **NEW VALUE** in hex (`3F`, `0x3F`, `3Fh`) or switch
to **DEC**, or click the bit boxes under it to flip single bits; a flag has
**0** / **1** buttons instead. **SAVE** (or Enter) writes it into the running
sim; **CLOSE** or Esc leaves without writing.

* Paused, the value is written at once and a fresh snapshot follows, so the
  views show it; **RUN** or **STEP** carries on from it. This is the way to
  try a change: pause, set the byte or flag, then step through the code that
  reads it.
* Running, it is written at once too, but the firmware may change it again
  straight away (a value it recomputes every pass, such as the RPM in 37h).
* The write isn't an instruction's, so it is not in the write log and does
  not trip a watch.
* A log review can't be changed: there the views stay read-only.

![Editing a DME flag: FLAGS_23 bit 5, FUEL_CUT_FLAG](manual/live-edit-flag.png)

![Editing a KLR RAM byte](manual/live-edit-klr-ram.png)

---

## 6. The code debugger

Open **DME CODE ↗** or **KLR CODE ↗** (row 3 of the tabs). Each opens a
window with the run bar, the breakpoints, the stack, the disassembly and the
instruction trace for that CPU.

![DME CODE window paused after RUN TO](manual/live-dme-code-runto.png)

### Run bar

| Control | Does |
|---|---|
| **▶ RUN / ⏸ PAUSE** | As on the main page |
| **↺ RESTART** | As on the main page: kill the sim and start again at t=0 on the loaded ROM images (with any byte edits). Breakpoints stay set, and disabled ones stay listed |
| *N* + **STEP DME** / **STEP KLR** | Run until this CPU has executed *N* instructions, then pause the whole simulation. Both CPUs share one simulated clock, so the other CPU only advances over that same short interval (a few instructions at most) and stops at the same moment |
| *ms* + **RUN TO** (or Enter) | Run until that simulated time, then pause |

The engine speed at that moment shows under the sim time. The window title
also shows the state and time, so you can tell where the sim is from any
window.

### The listing

The header shows the CPU, the current **PC** and the routine it is **in**
(the nearest label above the PC).

Each row shows, from left to right:

* the breakpoint marker (● red, ● amber when it has a condition, ○ when
  disabled)
* the address and its label
* the instruction and its operands, with full-length names from the
  disassembly workbooks. A code label in the operands (a `call`, `jmp` or
  branch target) is underlined: **click it** to go to the row that defines
  it, with the search box set to that label so **◀ ▶** step through every
  place that uses it
* **values** (blue): the operands as this instruction saw them the last time
  it ran, before it executed, e.g. `A=E7 R3=19`, `DPTR=1138`, `R0=37
  A=@R0[37]=15`. It stays blank for instructions that are not in the recent
  trace
* the instruction bytes

The PC row is highlighted green. Recently executed rows are lightly shaded.
Hover a row for the workbook's description of that line.

**Finding code.** Type in the **label or hex** box:

* Part of a name highlights every row whose label matches, and every row
  whose operands use a matching name (a code label, a RAM or bit name, an
  SFR; not the CPU's own registers such as `A` or `R0`, nor `#` immediates),
  as you type. So `lambda` finds both the rows labelled `lambda…` and every
  instruction that uses a `lambda…` name. **Enter** or **▶** goes to the
  next match and **Shift+Enter** or **◀** to the previous one. The counter
  shows `3/12`.
* A hex address followed by **GO** goes to that address.
* **PC** returns to the program counter. Every stop also returns there.

**Hex / decimal.** The two small boxes beside the search convert between
hex and decimal: type in either and the other follows (`hex h = dec`). A
negative decimal shows as 8-bit (down to −128) or 16-bit two's complement.
Hover them for the binary and, for a byte or word with the top bit set, its
signed value. **×** clears them.

### Editing the ROM bytes

The bytes column on the right of each row can be edited, while the sim is
paused, to change an opcode, an operand or an address in the image the sim
is running:

1. **Click the bytes** of a row (not the rest of the row, which sets a
   breakpoint). They open as a text box.
2. Type the new bytes in hex, with or without spaces (`02 10 08`,
   `021008`). **Enter** writes them, **Esc** cancels. Fewer bytes than the
   instruction has change only its first bytes; more bytes run on over the
   instructions after it (up to 16).
3. The edit applies **live**: the bridge loads the edited image into the
   EPROM in place, so the CPU keeps its PC and RAM and runs the new code from
   its next instruction. Nothing restarts.

After an edit:

* The listing is decoded again from the edited instruction, so the
  mnemonic and operands match the new bytes. If the instruction got longer
  or shorter, the rows after it re-flow until the code lines up with the
  listing again.
* Edited rows are marked with an amber **✎**. Their bytes are amber where
  they differ from the image as loaded; hover them to see the original
  bytes.
* Decoded rows use the workbook's labels and register names where it has
  them, and plain addresses (`0x1008`) elsewhere. A KLR `call` or `jmp` is
  decoded in the 2K bank it sits in.

Edits add up, and they stay through **↺ RESTART** (the simulator boots on
the edited image).

* **↶** on an edited row puts back that row's original bytes.
* **REVERT ALL**, in the listing header, puts back the whole image as it
  was loaded.
* Loading another image (**LOAD .mem**, a setup or a snapshot) drops the
  edits.

**Modified images.** While an image has edits, its name shows in **red
with (modified)** everywhere an image name appears: the ROM IMAGES row, the
code window header, the snapshot list and its INFO, COMPARE IMAGES, the map
graphs and a log's ROM line.

**Click the red name** (or **✎ N bytes edited** in the code window header)
to see the list of edits. Each entry shows the changed bytes and the code
before (**was**) and after (**now**).

* **COPY** puts the list on the clipboard as plain text.
* **⬇ .bin** downloads the edited image as a raw binary file. The
  **⬇ .bin** in the ROM IMAGES row does the same for the image in either
  EPROM. Both are for edits not yet saved; the ROM IMAGES row's button is
  greyed out unless that EPROM holds unsaved edits.
* Once you have saved the image (**SAVE AS**, below), download it with
  **⬇ \<name\>.bin** instead.

**Saving the edits as an image.** At the bottom of the list of edits:

1. **SAVE AS NEW IMAGE**: type a name and **SAVE**. The image gets a folder
   of its own beside the repo's images, `bin_images/<cpu>/edited/<name>/`,
   holding `<name>.mem`, the list of edits (`<name>.mem.edits.txt`),
   **`<name>.bin`**, the raw EPROM contents (8192 bytes DME, 4096 KLR, in
   address order) for an EPROM programmer, and **`<name>.xlsx`**, its own
   disassembly workbook: the original image's workbook with the edited code
   decoded again and highlighted, and a sheet of the bytes changed (written a
   few seconds after the save). Images saved before this, in `obj/roms/<cpu>/`,
   are still found. **⬇ \<name\>.bin** downloads it. With **run it now** ticked the
   sim switches to it in place (paused). It is then in every image list:
   **LOAD .mem**, **COMPARE IMAGES** and setups. Its
   debug listing is the original image's, with the edited places decoded again
   (`<name>.mem.base` names the original; `asm_select.sh` uses its tables).
2. **MAKE A SETUP**: name a DME + KLR pair (the saved image and an image for
   the other CPU) and **SAVE SETUP**.

<a id="setups"></a>**Setups.** A setup is a named DME + KLR image pair, with the car's
injectors, turbo and boost hardware. The **SETUP** picker
in the ROM IMAGES row lists the built-in pairs (1989 stock, 1986 stock,
CarPokes performance and others) and your
saved setups.

* **LOAD SETUP** (while paused) loads both images. With **RESTART AFTER
  LOAD** ticked, the simulator restarts at t=0.
* **✕** deletes a saved setup. The images themselves stay.
* To make a setup from scratch:
  1. Press **＋ NEW** (or **＋ New setup…** at the bottom of the picker).
  2. Type a name.
  3. Pick the DME and KLR images. Any `.mem` the bridge lists can be
     used: the built-in ones, uploaded ones, and images saved from edits
     (marked **(edited)**).
  4. Set **INJECTORS**: the car's injectors' rated flow in cc/min at 3 bar
     and its fuel pressure regulator (FPR) in bar. Leave the stock 951's
     384 cc/min and 2.5 bar for a stock car.
  5. Set **BOOST**: tick **stock cycling valve** or **boost controller**, or
     neither. Type the **WASTEGATE SPRING** in psi (stock: 7) and, for a boost
     controller, its **TARGET** in psi. The boost never limits below the spring.
  6. Pick the **TURBO**: K26/6 (1986 to 1988), K26/8 (1988 Turbo S, 1989 on)
     or Evergreen Raptor. The boost hardware and turbo start as the stock
     car's for the images you picked.
  7. Press **SAVE SETUP**.
* **EDIT** opens the picked setup in the same form. A built-in setup can't be
  changed, so EDIT makes a copy under a new name.

  ![EDIT on a built-in setup: a copy with its images, injectors, boost hardware and turbo](manual/live-setup-edit.png)

* Saving under an existing setup's name replaces it (**REPLACE SETUP**).
  The built-in names cannot be used.

**Injectors.** A tune for bigger injectors gives shorter pulses. The fuel
model counts each pulse as flow / 384 of the stock 951's fuel, where flow
is cc/min x sqrt(FPR bar / 2.5). For example, 600 cc/min at 3 bar is 657.
The simulator picks the injectors for each DME image it loads:

1. The setup you loaded, if it names injectors. A built-in setup is the
   stock 951's.
2. Otherwise, a saved setup of the same image that names injectors.
3. Otherwise, a log-replay test added with **ADD REPLAY** for the same
   image (its cc/min and FPR).
4. Otherwise, the stock 951's.

**INJECTORS** in the ROM IMAGES row shows the injectors in use and where
they came from. A snapshot keeps the injectors it was saved with. A captured
log records the flow (`DME: [FUEL]`), so its checks scale the fuel limits to
match.

A saved setup's logs go in its own folder,
`$DMEKLR_TMP/dme_klr/<setup name>`, so each pair keeps its own logs. Any character other than letters, digits and
`_ . + -` becomes `_`: *My tune* writes to `dme_klr/My_tune`. A name whose
folder is already used by another setup (a built-in one, or *My_tune*
beside *My tune*) is refused. Setups are kept in `obj/roms/setups.json`.

### Breakpoints

* **Click any row** in the listing to set a breakpoint there, and click it
  again to remove it.
* The **BREAKPOINTS** strip lists them: the checkbox enables or disables one
  (a disabled breakpoint keeps its place and condition), clicking the address
  shows it in the listing, **✕** removes it and **CLEAR ALL** removes all of
  them.
* When the sim stops on a breakpoint, the run bar says
  `stopped: bp dme 0003` and the listing centres on it.

### Memory-condition breakpoints

A breakpoint can also carry a memory condition. It then stops only when that
PC is about to run **and** a RAM byte (DME iram / KLR ram, 00h-7Fh), or one
bit of it, compares true.

1. Set the breakpoint, then click **+if** next to it in the strip.
2. Pick the location. Search by name (`rpm`, `ENGINE_RPM_RAW`, `flags`…) or
   type a hex address (`37`). For a single bit write it as `21.3`.
3. Choose `==`, `!=`, `<` or `>`, and type the value in hex (a bit compares
   with 0 or 1).
4. Press **SET** (or Enter). The editor shows the value **now** so you can
   check the condition before you run.

![Editing a memory condition](manual/live-cond-editor.png)

The comparison is unsigned and uses RAM as it is when the instruction is
fetched, before it executes. The strip then shows the condition, e.g. `if 37h
ENGINE_RPM_RAW > 14h`. Hover it to see whether it is true now, or click it to
edit it, or to remove it with **NO CONDITION**. When it stops, the run bar
and the strip show the value it compared:

![Stopped on a conditional breakpoint](manual/live-bp-hit.png)

`stopped: bp dme 0003 · iram[37h] ENGINE_RPM_RAW = 15h (21) (condition > 14h)`
and `hit: 15h (21)` beside the breakpoint.

Some useful patterns:

| Breakpoint | Stops |
|---|---|
| `0003` (ex0int) `if 37 > 4B` | In the reference-sensor interrupt, only above 3000 rpm (37h × 40) |
| A routine `if 23.5 == 1` | Only while fuel is cut on overrun (FuelOffCoast, 23h bit 5) |
| A store instruction `if 58 != 0` | Only while the overload timer is running |

Breakpoints and their conditions are saved in snapshots and survive LOAD.

### Where the CPU came from

* **CAME FROM `05EA djnz R4, map_div_loop → 05DD` (7 instructions ago)**
  names the last jump, call, return or branch that led to the current code.
  After an interrupt it reads **INTERRUPT AFTER** with the instruction it
  interrupted. Click the address to see it in the listing.
* **STACK** dumps the stack area (DME 64h-79h; KLR 08h-17h, its 8-level stack) with the
  stack pointer boxed, then decodes it: `ret → 0546 in 3D_Map_jmp`,
  `reti → 0585 in inr_get_map_addr` with the saved PSW, and `push B = 00 at
  051D`. Click an entry to see it in the listing. A red **SP OUTSIDE STACK
  AREA** means the stack has overrun.
* **LAST N EXECUTED** is the instruction trace, oldest at the top and newest
  at the bottom, up to the last 512 instructions. `↳` and a dashed rule mark
  where control arrived by a jump, call, return or interrupt. Repeats of one
  instruction or a short loop collapse into one block with **×N** (the values
  shown are from the last pass). Click a row to show it in the listing. The
  trace is fetched each time the sim stops.

### From a terminal

The same commands work without the page, typed into `obj/dme_klr_live`
directly or posted to the bridge:

```sh
curl -X POST --data 'bp add dme 024E if 37 > 14' http://127.0.0.1:8951/cmd
curl -X POST --data 'until 2500' http://127.0.0.1:8951/cmd
```

The full list is in [section 11](#11-reference).

### Performance: time in each routine

**DME PERF ↗** and **KLR PERF ↗** (beside the CODE buttons) open a window
that times every routine of that CPU as the sim runs:

* a **CALL** (8051 `LCALL` / `ACALL`, 8048 `CALL`) from the routine's first
  instruction until its `RET` comes back to the instruction after the call;
* an **INT**errupt from its vector until `RETI` (DME) or `RETR` (KLR).

Each row is one routine, named by the label the CODE window shows at its
entry, with the number of calls and the **MIN / AVG / MAX / TOTAL** time, in
µs or in machine cycles (**CYCLES**: 12 clocks on the 8051, 15 on the 8048).
**% TIME** is TOTAL as a share of the time profiled; the header also gives
the share of the CPU spent in interrupts. Click a heading to sort; type in
the box to find a label or address.

![DME PERF: the 1989 DME's routines after 3 s of warm idle, longest total first](manual/live-dme-perf.png)

![KLR PERF: the KLR's timer interrupt and routines over the same run](manual/live-klr-perf.png)

Above, after 3 s at warm idle: on the DME, `call_rd_adc_prc` takes the most
time and interrupts take about 11% of the CPU; on the KLR, the `timer_int`
interrupt is the largest item and interrupts take about 15%. The shares add
to more than 100% because a routine's time includes the routines it calls
(`map_lookup`'s includes `Get_Map_Addr`'s).

The simulator keeps a call stack, so nested calls and interrupts are counted
where they belong. With **less interrupts inside** ticked (the default), an
interrupt taken while a routine ran is left out of that routine's time and
counted in the interrupt's own row; untick it for the time from call to
return as the clock saw it. A routine's time includes the routines it calls.

The counts go on from reset (or a snapshot load) while the sim runs,
updating about once a second and at each stop. **↺ RESET** starts them again
from now. A routine that hasn't returned yet (the main loop, a call in
progress) appears once it returns. A return that matches no call (a computed
jump done with `PUSH` and `RET`) isn't counted, and the window says how many
there were.

Log replays carry the same profile for the whole run: each ends with a
`DME: [PROF]` and a `KLR: [PROF]` line. **CAPTURE LOG** adds the live profile at the moment
of the capture. Open such a log for review and **DME PERF** / **KLR PERF**
show it below the tabs, without RESET. With the bridge running, the routines
are named from the log's own ROM image; without it they show by address.
Older logs have no profile, and the buttons stay greyed out for them.

![DME PERF in log review: the profile at the end of warm_idle_5s](manual/log-dme-perf.png)

---

## 7. Debugging a log at a chosen time

A log is a record of a run. To step through the code behind it you need the
simulator to **run the same stimulus up to the same moment and stop there**.

A live run can be brought back to a moment as described here. A log replay
can be reviewed, but not opened in the debugger.

### A run from the live simulator

The live sim is deterministic for the same inputs, so to get back to a moment:

* **RUN TO** that time from a fresh start (**↺ RESTART**, then enter the time
  in a code window and press **RUN TO**). This works when you didn't move any
  inputs before that time.
* If you changed inputs on the way, or want the moment of a warning, use a
  **snapshot**: one is saved on every warning (📷 in the warnings box), and
  **SAVE NOW** takes one by hand. **LOAD** restarts the sim at that moment,
  paused, with the same model state, inputs, breakpoints and ROMs. Then
  debug as above, with the inputs still yours to change.
* **PAUSE ON WARNING** stops the sim at each warning so you can look at it
  straight away.

### Limits

* A log from somewhere else, with no snapshot behind it, can be
  reviewed but not re-run.

---

## 8. Snapshots

A snapshot holds **the whole model**: both CPUs' registers, RAM and pipeline
state, the EPROMs, ADCs, timers, the engine, AFM, O2 and knock models, the
inputs, the breakpoints and the last 512 instructions of each CPU. Loading one
gives the same run as the original from that moment on.

![The SNAPSHOTS list with INFO open](manual/live-snapshots.png)

| Control | Does |
|---|---|
| **SNAPSHOTS (n)** | Click to open or close the list. A new snapshot opens it |
| label + **📷 SAVE NOW** | Save now, under that label (taken within a few ns, at the next quiet moment) |
| **AUTO ON WARNING** | Save one on each warning or error. At most once per simulated second per kind of warning, and 25 per run |
| **PAUSE ON WARNING** | Also pause after each warning's snapshot |
| **UPLOAD .dmesnap** | Add a snapshot downloaded earlier |
| **✕ CLEAR WARN (n)** | Delete every **WARN** snapshot, after asking. The others stay |
| **LOAD** | Restart the sim from it, paused (asks first if the sim is running) |
| **INFO** | Saved time, trigger, PCs, inputs, ROM identity (SHA-256, CRC32, listing), CPU registers, breakpoints |
| **⬇** | Download it as one `.dmesnap` file |
| **✕** | Delete it |

The coloured tag on each row tells you its kind: **WARN** / **FAIL** (red),
**MANUAL** (blue) and **UPLOAD** (amber).

After a LOAD:

* the sim is paused at the snapshot's time, and the stats and IRAM views show
  the restored RAM
* the charts show the run's last 60,000 lines before it, so the lead-up is
  there
* RPM, AFM and boost that were on **auto** are pinned at their values then,
  so the engine holds that operating point while you step. Tick **auto** to
  let the model take over again. The other inputs are restored as they were
* the SNAPSHOTS row shows `running from snapshot <id>`

A snapshot loads only into the **same build** of the simulator, so one from
another package version may be refused with a red message. To share a moment
with someone on a different version, send them the INFO (inputs, ROMs, time)
instead.

Snapshots are kept in `data/dme_klr/snapshots/` in the package folder, or
in `$DMEKLR_TMP/dme_klr/snapshots/` when `DMEKLR_TMP` is set. The other
cars keep theirs under `dme_na`, `dme_911` and `dme_e30`.

---

## 9. Charts, Timeline and Maps in detail

### Zoom and navigation (every chart)

| Action | Does |
|---|---|
| Drag across a chart | Zoom to that span |
| Ctrl/⌘ + wheel, or pinch | Zoom in or out around the pointer |
| Shift + wheel | Pan |
| Double-click, or **RESET ZOOM** | Whole run again |
| Click (no drag) | Move the scrubber to that time |
| Hover | Synced tooltip across the charts of the tab |

DME CHARTS, KLR CHARTS, TIMELINE and the MAPS tabs **share one time zoom**:
zoom one and the others follow. The RPM tabs have their own RPM-range zoom.
In live mode a zoomed chart holds its window while the run goes on.

### TIMELINE

![TIMELINE](manual/log-timeline.png)

![The TIMELINE BOOST and CV DUTY graphs: a full-throttle run with Turbo Loop Control on](manual/log-timeline-boost.png)

DME and KLR on one time axis: engine speed (stimulus and the firmware's
`prpm`), ignition (advance, dwell, KLR IGN_OUT pulses), fuel/idle, the raw ADC
inputs and the ADC values in DME RAM, the boost in psi, the cycling valve's duty
and the wastegate's opening, the KLR, and **DME PHASE / KLR PHASE**
event markers (toggle them at the top). The tooltip lists phase events within
±60 ms.

The **LAMBDA** graph shows what the O2 sensor does to the fuel:

- **lambda correction**: how much fuel the DME adds (above 0) or takes out
  (below 0), in percent. It is 0 while the DME isn't correcting, and has no line
  on a car coded without it.
- **O2 sensor**: 1 rich, 0 lean. A working sensor keeps switching. An open one
  reads rich.
- **closed loop**: 1 while the DME corrects from the sensor. It stops at full
  throttle and high load, and on a cold engine.

**MEMORY PICKER** charts anything you choose against time:

1. Pick the source: **DME iram**, **KLR ram**, **DME map / table** or **KLR
   map / table**.
2. Search by name or hex address (`37`, `rpm`, `lambda`…), or by map number,
   address or name for maps. For a bit, enter it in the **bit** box.
3. **ADD** (or Enter). Each pick gets a coloured chip. Click the chip to hide
   or show it, use the unit selector to change how the tooltip shows the value
   (raw, ADC volts, battery volts, °C, RPM), and **✕** to remove it.

**MEMORY vs RPM** does the same against engine speed. Your picks are
remembered in the browser.

### DME MAPS / KLR MAPS

![DME MAPS](manual/log-dme-maps.png)

One small chart per map or table, showing the value the firmware got back from
each lookup over time. The header of each gives the map number, its name, 2D or
3D, its purpose, ROM address and input axes. The footer gives how many lookups
were logged, the range and the inputs at the hovered point.

* **filter** by number, name or purpose. **NUMBERED MAPS**, **DIRECT
  TABLES**, **OTHERS IN LOG** and **LOOKED UP ONLY** choose what is listed.
* **Click a chart's title** to see that map as it is in the ROM: a 2D map as
  a curve, a 3D map as a surface beside the raw grid, tables as steps or bars.
  The graphs come from the bridge (`map_graphs.py`), so **the bridge must be
  running even in log mode**. In log mode they are drawn for the ROM the log
  names, by hash, and once per ROM (about 20 s the first time).
* **DME RPM MAPS / KLR RPM MAPS** show only the maps with RPM as an input,
  each lookup a point against engine speed. A 3D map's points are coloured by
  its other input. KLR lookups are placed at the DME's RPM at that time.

### KLR overview and boost control

KLR OVERVIEW includes the boost-control view: the target from the KLR boost
map (by throttle from ram 43h and RPM) against the measured `ram[52h]`, in
psi / inHg.

---

## 10. ROM images

### Your own ROM images (lite package)

The lite package includes no ROM images: the firmware belongs to Bosch,
Porsche and the tuners who made it. You supply your own.

1. **Get dumps of the DME and KLR EPROMs.** Read your own chips, or find
   the images in the
   [944 Turbo ROM thread on carpokes](https://carpokes.com/viewtopic.php?t=4424).
   The best-known KLR images there are `klr_1267355131.bin` (1986),
   `Stock1987_951KLR.bin` (1987) and `89KLR.BIN` (1989). **The 86KLR.BIN
   file shown there is invalid.**
2. **Put them in the package.** Copy them into `bin_images/dme` and
   `bin_images/klr`, under any name. They can be raw `.bin`, Intel HEX
   `.hex` or `.mem` files. Then start `run_lite.sh` (or `run_lite.cmd`).
   You can also load them from the dashboard with **LOAD .mem** (see
   [Loading images](#loading-images)).
3. **The standard images are recognized automatically.** The '86, '89 and
   Performance DME, and the '86, '87 and '89 KLR, are recognized by their
   contents (their SHA-256 checksum), whatever the file is called. At
   start, each one is:
   * written under the name the simulator uses
     (`89DME_951pin.mem`, `87KLR_951.mem`, …);
   * given its disassembly workbook, with every label and comment, built
     on your computer from your image.

   The package carries only the annotations (in
   `dme/disassemble/annotations/` and `klr/disassemble/annotations/`),
   never the code itself. They are applied only to the exact image they
   were written for. Any other image runs too, with a listing decoded
   from its bytes.
4. **Which image runs first.** The simulator starts on `89DME_951pin.mem`
   and `89KLR_951.mem` when you have them, and otherwise on another image
   in the folder.
5. **The other cars' images are known by name only.** Put the 944 NA's,
   the E30's and the 911's DME images in `bin_images/dme` under these
   names, as `.bin` or `.mem`: `944NA_Rogue88_28pin`,
   `BMW_E30_325i_081` / `BMW_E30_325i_073`, `911_87USA_082` /
   `911_84USA_24pin`. Each car's simulator starts on its image
   ([The other cars](#the-other-cars)).

**The 1986 DME (a 4 KB chip).** The 1986 DME's EPROM is a 4 KB 24-pin
2732. It holds only the **upper half** of the 8 KB image the simulator
loads. The simulator's 1986 image, `28PIN_86DME.mem`, is the lower 4 KB
of the '88 DME image followed by the 1986 chip's 4 KB. The '88, '89 and
Performance images all have the same lower 4 KB, so any of them can supply
it:

1. Put your 4 KB dump in `bin_images/dme`.
2. Also put a full 8 KB DME image there: `28PIN_88SDME.BIN`,
   `89DME_951pin.bin` or the Performance image.
3. The start scripts, **LOAD .mem** and `rom2mem.py` then put the 4 KB dump
   after the full image's lower half.

To do it by hand:

```sh
python3 bin_images/rom2mem.py 86_chip.bin bin_images/dme/28PIN_86DME.mem --cpu dme --lower bin_images/dme/89DME_951pin.bin
```

**Other Porsche and BMW ROM images.** These sites have other images.

> **Not verified.** This project has not checked these sites or their
> images. They are listed for information only. Check an image before you
> rely on it.

* Free: [TunerPro Porsche bins](https://www.tunerpro.net/download/bins/Porsche/),
  [TunerPro forum thread](https://tunerpro.net/forum/viewtopic.php?t=5824),
  [TunerPro BMW bins](https://www.tunerpro.net/download/bins/BMW/),
  [ecuconnections forum](https://www.ecuconnections.com/forum/viewforum.php?f=7)
* Commercial: [ecubin.com](https://www.ecubin.com/),
  [Protomotive OEM binaries](https://www.protomotive.com/wp422/product-category/diy/oem_binaries_for_diy_tuning/)

To install images from any folder (on Windows, use `py` in place of
`python3`):

```sh
python3 dme_klr/rom_annotations.py install ~/roms/*.bin
```

### Loading images

The **ROM IMAGES** row (in live mode) shows the `.mem` image in each EPROM
and the workbook its listing comes from (for example
`ASM: disassemble1989.xlsx`).

**LOAD .mem** (while paused) loads another image into that CPU:

* It takes a `.mem` image, a raw binary (`.bin`) or an Intel HEX file
  (`.hex`). A `.bin` or `.hex` is converted to `.mem` as it is saved.
* An image larger than the EPROM (8192 bytes for the DME, 4096 for the
  KLR) is refused. So is a KLR image loaded into the DME.
* With **RESTART AFTER LOAD** ticked (the default), the simulator restarts
  at t=0 on the new image. Unticked, the image is swapped in place and the
  CPU carries on from its current PC and RAM.
* A 4 KB DME image is taken as the 1986 DME's chip. It is put after the
  lower 4 KB of a full DME image in `bin_images/dme` or in your uploads
  (see above). If there is none, it is refused with a message that says
  so.
* Uploaded images are reused on every restart, until you load another
  image or restart the bridge.

  > **Note:** Reloading the browser page resets the images to the defaults.

**The listing follows the image.**

* Known images (the '86, '89 and Performance DME, and the '86, '87 and '89
  KLR) are matched to their workbook by content.
* An image of your own gets a workbook made for it the first time it
  loads: `dme/disassemble/variants/<name>.xlsx` (for the KLR,
  `klr/disassemble/variants/`). It is built from the reference workbook
  (`disassembleperformance.xlsx` or `87KLR951.xlsx`):
  * rows whose code is the same as the reference keep all their
    annotations;
  * the other rows are disassembled from the new bytes and highlighted.

  The listing then comes from it (`ASM: variants/<name>.xlsx`). You can
  annotate it like any other workbook. It is rebuilt only when the
  reference workbook, its generator or the image changes; the old copy is
  kept as `<name>.prev.xlsx`. So copy any notes that must survive a
  rebuild into the reference workbook. The `variants/` workbooks are not
  git-ignored, so you can commit them.
* Building a workbook needs bash and Python with pandas and openpyxl.
  Without them, an unknown image shows **ASM: no workbook** in amber, and
  the listing may not line up with the code.

**Editing.** You can edit the loaded image's bytes in the code windows,
live, then download the edited image as a `.bin` or save it as a new image
(section 6, [Editing the ROM bytes](#editing-the-rom-bytes)). An edited
image's name shows in red with **(modified)**.

**Starting with other images.** Set `DME_ROM_DIR` / `DME_ROM_FILE` and
`KLR_ROM_DIR` / `KLR_ROM_FILE` for `run_lite.sh`. For
example:

```sh
DME_ROM_DIR=~/roms/ DME_ROM_FILE=my_chip.bin ./run_lite.sh
```

The file may be a `.mem`, `.bin` or `.hex`. A `.bin` or `.hex` is converted
to `.mem` first.

**Converting an image yourself:**

```sh
python3 bin_images/rom2mem.py my_chip.bin [my_chip.mem] [--cpu dme|klr] [--lower <full DME image>]
```

`--cpu` checks that the image fits that CPU's EPROM. With `--cpu dme`, a
4 KB image is put after the lower 4 KB of the `--lower` image, or of a full
DME image in `bin_images/dme`. `--lower none` keeps it at 4 KB.

### From ROM image to assembly view

A dumped EPROM is turned into the `.mem` file the simulator loads, and a
disassembly workbook is matched to it so the debugger can show annotated
assembly next to the running code.

```mermaid
flowchart TB
    BIN["EPROM Dump<br/>.bin"]
    HEX["Intel HEX<br/>.hex"]
    MEM["Simulator Image<br/>.mem (One Byte Per Line)"]
    SIM["DME / KLR Model<br/>Loads It With #36;readmemh"]

    BIN -- "bin2intelhex.py" --> HEX
    HEX -- "intelhex2veriloghex.py (DME)<br/>hex2mem48.py (KLR)" --> MEM
    MEM --> SIM

    SRCX["Hand-Annotated Workbook<br/>disassembleperformance.xlsx (DME)<br/>87KLR951.xlsx (KLR)"]
    VAR["Workbook For This Image<br/>E.g. disassemble1986.xlsx"]
    MEM -- "build_variant.py:<br/>identical code keeps its notes,<br/>changed code re-disassembled<br/>and highlighted" --> VAR
    SRCX --> VAR

    TAB["Disassembly Tables<br/>asm_opcode_ins.hex, asm_instr.hex,<br/>asm_operands*.hex, test_sim.hex,<br/>memory_byte_map.hex, asm_full.json"]
    VAR -- "asm_select.sh<br/>xlsxinstr2veriloghex.py,<br/>xlsx2veriloghex.py" --> TAB

    TAB --> VCD["Simulator Trace<br/>Instruction Text In The Logs"]
    TAB --> BR["Bridge /asm"]
    BR --> UI["Dashboard Listing<br/>Labels, Comments, Breakpoints"]
    SIM -- "PC, RAM" --> UI
```

`asm_select.sh` runs automatically when a ROM loads. It
picks the workbook for the ROM in use and rebuilds the generated workbook and
tables only when their source is newer. A custom image with no workbook
still runs, but its listing shows **ASM: no workbook** and may not line up
with the code.

---

## 11. Reference

### URL parameters

| Parameter | Does |
|---|---|
| `?log=<url>` | Fetch and open that log |
| `?live` | Connect to the bridge at `http://127.0.0.1:8951` |
| `?live=<url>` | Connect to a bridge elsewhere, e.g. `?live=http://127.0.0.1:8944` for the 944 NA's bridge (8911 the 911's, 8325 the E30's) |

### Simulator commands

> **Note:** These have not been tested in this release.

Typed into `obj/dme_klr_live` or posted to `http://127.0.0.1:8951/cmd`, one
per line:

| Command | Does |
|---|---|
| `run`, `pause` | Free-run, stop |
| `step dme\|klr [N]` | Run N instructions of that CPU |
| `until <ms>` | Run to that simulated time, then pause |
| `set <input> <value\|auto>` | `tps rpm afm boost fuel_qual coolant airtemp battery altitude ac cat o2 knock knock_revs knock_cyls`, plus `dme_tps klr_tps` (terminal only). `knock 2` knocks the cylinders in `knock_cyls` until `knock 0`, `knock_revs N` gives N knocks on each of them (engine cycles); `knock_cyls <mask>` picks them (bit 0 = cylinder 1 … bit 3 = cylinder 4, default 15); `knock 1` (the log replays') once per revolution, which reaches only 2 of the 4 cylinders. |
| `bp add\|del dme\|klr <hex>` | PC breakpoint |
| `bp add dme\|klr <hex> if <mem>[.<bit>] <op> <val>` | Conditional breakpoint (`==`, `!=`, `<`, `>`; unsigned; hex) |
| `bp clear` | Clear all breakpoints |
| `trace dme\|klr [N]` | Last N instruction addresses |
| `prof [dme\|klr]`, `prof reset [dme\|klr]` | Print the routine profile (`SIM: [PROF]`, the PERF windows), or start its counts again |
| `interval <ms>\|default` | Simulated ms between DS snapshots (the RESOLUTION box), 1 to 10000; `default` goes back to the build's. Answers `SIM: [INTERVAL] ms=<n> default=<n>` |
| `snap` | Dump a RAM snapshot now |
| `poke dme\|klr <mem>[.<bit>] <val> ...` | Write a RAM byte (DME iram / KLR ram, hex address, hex value) or one bit of it (`0` / `1`), paused or running; several pairs are written at the same moment. Answers `SIM: [POKE] dme 23.5 0->1` per write; paused, a fresh snapshot follows (the dashboard's memory editors) |
| `rom dme\|klr <path>` | Load a `.mem` image (paused) |
| `save [label]`, `load <dir>` | Save or restore a snapshot |
| `autosnap on\|off\|max <n>`, `breakonwarn on\|off` | Warning snapshots |
| `status`, `quit` | |

### Bridge options

`./run_lite.sh` (or `run_lite.cmd`) passes these options to the bridge:

| Option | Does |
|---|---|
| `--all` | Starts every car's bridge at once, each on its default port: 951 on 8951, 944 NA on 8944, 911 on 8911, E30 on 8325. Must come first. Cannot be combined with `--port` or `--variant`. **Ctrl+C** stops them all |
| `--variant 951\|na\|e30\|911` | Which car to run (default 951). `na` is the 944 NA ([section 12](#12-the-944-na-no-klr)); `911` and `e30` are the Porsche 911 and the BMW E30 (sections 13 and 14) |
| `--port <n>` | The port to listen on. Defaults: 8951 (951), 8944 (NA), 8911 (911), 8325 (E30) |
| `--sim <path>` | The simulator to run (default `obj/dme_klr_live`) |
| `--snapdir <dir>` | Where snapshots go |
| `--mapcache <dir>` | Where the map-graph cache goes |
| `--dme-asm <dir>`, `--klr-asm <dir>` | Use a fixed listing instead of the one that follows the ROM |
| `--allow-origin <origin>` | Also answer pages from this web origin |

### Troubleshooting

| Symptom | Cause / fix |
|---|---|
| **● OFFLINE** and a red note | The bridge isn't running, or is on another port. Start `run_lite.sh`, or use `?live=<url>` |
| Logs and snapshots are not in the package's `data/` folder | `DMEKLR_TMP` is set in your shell, and the package uses that folder in place of `data/`. Check with `echo $DMEKLR_TMP`. Remove it from your shell profile and open a new terminal, or start it with `env -u DMEKLR_TMP ./run_lite.sh` |
| Only one car in the **▶ car picker** | Only that car's bridge is running. Start the others with `./run_lite.sh --all`, or one at a time with `--variant` |
| Clicking a tab in live mode does nothing | The browser blocked the pop-up. Allow pop-ups for the page |
| `No disassembly from the bridge.` | The bridge couldn't read the asm tables. Check its terminal output |
| **ASM: no workbook** | The ROM image has no matching workbook, so the listing may not line up |
| A map title shows no graph | The bridge isn't running, matplotlib is missing, or the log's ROM isn't in `bin_images/` or the uploaded images |
| Snapshot LOAD refused (red under the list) | It was saved by a different build. Reproduce it from its INFO |
| `No map lookups in this log` | The log predates the `[LKUP]` lines |

---

## 12. The 944 NA (no KLR)

The debugger also runs the **944 NA** DME. It is the same Motronic DME
model, with the KLR taken out and the DME's own pins wired the way the
944 NA uses them.

The NA is a second simulator with its own bridge, on port **8944** instead
of 8951. So the 951 and the NA can run side by side, each in its own
browser window. Almost everything in this manual works the same on the NA:
log review, the code debugger, snapshots, capture, the maps and the
timeline. This section covers only what is different.

![The 944 NA live page at full throttle](manual/na-live-main.png)

### Starting the NA

**Lite package.**

1. Put the NA's DME dump in `bin_images/dme` as
   `944NA_Rogue88_28pin.bin` (or `.mem`). The image used in this project
   came from Rogue Tuning's
   [free 944 tuning tools](https://roguetuning.com/diy_free_944_tuning_tools)
   page.
2. Start the NA's bridge from the package folder, in either of two ways:

   ```sh
   ./run_lite.sh --variant na      # the NA alone, in a second terminal (Windows: run_lite.cmd --variant na)
   ./run_lite.sh --all             # or every car at once, in one terminal
   ```

3. Open **http://127.0.0.1:8944/?live** in its own browser window, or pick
   the NA in the header's **▶ car picker**.

The 951 can keep running on 8951; the two are independent.

**Telling them apart.** The bridge tells the page which car it runs. On the
NA the header reads **PORSCHE 944 NA DME — SIMULATION DEBUG CONSOLE**, with
*PORSCHE 944 NA (NO KLR)* under it. A log loads the same way: a log with
`NA:` lines and no `KLR:` lines is shown as an NA log.

Each bridge keeps its own snapshots, captures and logs. The NA's go under
`$DMEKLR_TMP/dme_na` (in the lite package, `data/dme_na`), so a 951 snapshot
never shows in the NA's list, and the other way round.

### Choosing a setup

Every saved setup is tagged with the car it is for: **951** (a DME + KLR
pair) or **944 NA** (a DME image alone). Each bridge lists, loads, saves and
deletes only its own car's setups, so the **SETUP** picker on the NA page
shows only NA setups, and the 951 page only 951 setups. Setups saved before
the tag existed are 951 setups.

![A new 944 NA setup: a name and a DME image](manual/na-new-setup.png)

On the NA, **＋ NEW** asks for a name and a DME image only. There is no KLR
picker in the ROM IMAGES row or in the setup form, and no DME + KLR pairs. A
name belongs to one car: saving an NA setup under the name of a 951 setup is
refused (*"<name> is a 951 setup"*), and the same the other way round. The
NA starts on `944NA_Rogue88_28pin.mem`, and its listing comes from
`disassemble944na.xlsx`, the NA image's own workbook.

### What the NA leaves out

The NA has no KLR, no turbo and no knock sensor, so the page leaves out
everything that comes from them:

| On the 951 | On the NA |
|---|---|
| KLR tab row (KLR OVERVIEW, KLR CODE, KLR CHARTS, KLR MAPS, ...) | Not shown. Only the DME tabs and TIMELINE |
| KLR image in ROM IMAGES and setups, and LOG REPLAYS | Not shown |
| **BOOST MAP** and **KNOCK** inputs | Not shown. The other inputs (throttle, RPM, AFM, FQS, temperatures, battery, altitude, region, AC, O2, cat) are the same |
| **BOOST** and **KLR IGN PULSE** live stats | Not shown |
| DME spark (pin 31, the KLR trigger) | **SPARK DWELL (PIN 1)**: see below |
| **OVERLOAD TIMER** (58h, the overboost fuel cut) in the live stats, DME OVERVIEW and DME CHARTS | Not shown. The NA has no overboost, and the timer read LOCKOUT at idle while fuel wasn't cut |
| TIMELINE: KLR PHASE markers, the KLR panel and KLR picks | Not shown. Your saved KLR picks stay for the 951 |

The engine model is the 951's with the NA's parts: 229 cc/min injectors
instead of 384, a 130-tooth flywheel instead of 132, and the NA's own AFM
curve, taken from the loaded image's AFM tables. The friction and the torque
per unit of fuel are still the 951's.

### Spark on pin 1

On the 951 the DME sends its spark command to the KLR, which retards it for
knock and drives the coil. On the NA the DME drives the coil itself:

| DME pin | 951 | 944 NA |
|---|---|---|
| 1 | Coil final stage, driven by the KLR's retarded spark | Coil final stage, driven by the DME's own spark command (**P1.1**): the coil is on while P1.1 is low and fires on its rising edge. No knock retard |
| 3 | Full load from the KLR | Full-load contact of the throttle switch (see below) |
| 31 | Trigger to the KLR (**P1.5**) | Not connected: P1.5 drives nothing |
| 32 | KLR spark back to the DME | Not connected |

![DME PORTS on the NA: P1.1 SPARK/TACH, P1.5 not connected](manual/na-dme-ports.png)

**DME PORTS** names P1.1 **SPARK/TACH** and P1.5 **NC (pin 31)**. The live
stat **SPARK DWELL (PIN 1)** is the time the coil is on before each spark,
measured on P1.1: about 5 ms at warm idle, falling to about 3.4 ms near
5000 rpm. On the TIMELINE the ignition chart shows each spark's dwell on
pin 1. Logs carry one line per spark:

    NA: [SPARK] <ms>,<A|B>,<deg BTDC>,<dwell us>,<iram 31h><iram 57h>

### The full-load switch (pin 3)

On the 951 the KLR tells the DME when the engine is at full load, on pin 3.
The NA has a full-load contact on its throttle switch wired to the same pin.
In the simulator it closes when the throttle is at **D0h** or more (the
**THROTTLE (TPS)** slider, or `set tps 0xD0`). D0h is a placeholder until it
is measured on a car.

### The load index (49h)

**LOAD (49h)** in the live stats, DME OVERVIEW and DME CHARTS is the load
the fuel and ignition maps are looked up with (the *map row*). Both the 951
and the NA compute it the same way in the DME; on the 951 the KLR only sends
the full-load flag, it never computes load. Once the engine has started
(code from 03A7h to 03FFh):

1. Air per revolution: the AFM reading (10h) is turned into flow with the
   AFM tables at 10F4h, 10FCh and 1104h, and divided by the engine speed
   (37h).
2. Clamp: the result is held between the limits at 1173h and 1174h. The
   full-load clamp at 1173h is **C0h** on the NA and DCh on the 951.
3. Smoothing: map 27 sets how fast it follows, and a low-pass filter keeps
   the result in **46:47** (*Load 46:47* in DME OVERVIEW).
4. Scaling: `storeloadval` (03FFh) stores the high byte of 46:47 × A4h × 16
   in **49h**. That is about 46:47 ÷ 25.

While cranking (below the idle start speed) the steps above are skipped:
49h and 46:47 get a start value from the image's tables instead (0381h to
03A5h).

As an example from the NA live sim, at warm idle 46:47
was 050Ah (1290) and 49h 33h (51); at full throttle 49h rose to C0h, then
fell as the rpm rose and the air per revolution dropped.

![DME OVERVIEW on the NA at warm idle: LOAD (49h) and Load 46:47](manual/na-dme-overview.png)

![DME CHARTS on the NA: idle, then full throttle from about 11 s](manual/na-dme-charts-wot.png)

The NA image's tables differ from the 951's in these places:

| | 951 | 944 NA |
|---|---|---|
| AFM flow per 32 ADC counts (10F4h, 10FCh, 1104h) | ×1.837 | ×1.79 |
| Full-load clamp (1173h) | DCh | C0h |
| Fuel per load at neutral lambda (warm idle) | 1.025 | about 1.25 |
| Injectors | 384 cc/min | 229 cc/min |
| Flywheel teeth | 132 | 130 |

Map 68 (44h) is gone on the NA, so the 28 maps after 16E0h sit 26 bytes
lower than on the 951. The NA image's workbook names them by map, so the
MAPS tabs and the listing use the 951's names.

### What to expect

From the stock NA image:

| Run | 944 NA | 951, for comparison |
|---|---|---|
| Warm idle | 838–848 rpm, lambda 7Fh–84h, 4° BTDC, 3.2 ms pulse | about 800–830 rpm |
| Part throttle, about 3000 rpm | settles at 2736 rpm, 29° BTDC | 2654 rpm |
| Full throttle, held near 6000 rpm | holds about 6020 rpm, under the rev limiter (6640 rpm) | near 6000 rpm |

That table is for the default image, `944NA_Rogue88_28pin` (Rogue Tuning's
'88 build).

#### The stock '86 image (077)

`944NA_077_1267355191_ORIGINAL.mem` (Bosch 1 267 355 191, the setup
`86_944_na`) is the stock '86 944 NA firmware. It shares the Rogue '88's
first 4 KB of code; 952 bytes of the upper 4 KB (maps, jump table and some
code) differ. Fuel, idle, enrichment and dwell come out the same as the
Rogue '88 to within 0.3%, but three cases
behave differently:

| Case | Stock '86 (077) | Rogue '88 |
|---|---|---|
| CH code plug fitted, 3000 rpm | open loop (O2 lean) on the CH maps: +6.1% fuel, 8° less timing than without it | closed loop; no fuel or timing change |
| RoW plug, 3000 rpm | timing unchanged | about 4° more timing |
| AFM open circuit | drops out of closed loop (O2 rich/disconnected) | stays in closed loop |

The CH difference is the code plug: the Rogue '88 has a `jb T0` at
0x1BE4 that sets LAMBDA_ENABLE whenever the plug is fitted, so CH cars run
closed loop. The stock image has no LAMBDA_ENABLE at all: its closed-loop
gates test REGION_CODE, so a CH car runs open loop on its own maps (O2 also
reads lean at idle and at 6000 rpm, where the timing doesn't change).

Other differences between the two images: the rev limit (about 6480 rpm
on the stock image, 6640 on the Rogue '88), the lambda temperature
threshold, the cold-start alternative maps (the stock image shares other
tables for maps 6, 20 and 45, and has no cold-crank thresholds), and the
values in most ignition and fuel maps.

---

## 13. The Porsche 911 Carrera 3.2

> **Known limits.** Some RAM is not mapped (so some dashboard fields mean
> nothing on the 911), the engine model is the 944 NA's, and its serial
> diagnostics aren't simulated. Check results against a car before you rely
> on them.

The 911 Carrera 3.2's Motronic runs on the same DME model, with no KLR, the
way the 944 NA does ([section 12](#12-the-944-na-no-klr)): the DME drives the
coil on pin 1 and reads full load from the throttle switch. Everything that
section says about the NA page (no KLR tabs, no boost or knock, SPARK DWELL
(PIN 1)) holds for the 911. This section covers what is different.

![The 911 Carrera 3.2 live page at warm idle](manual/911-live-main.png)

### Starting the 911

**Lite package.**

1. Put the 911's DME image in `bin_images/dme` as `911_87USA_082.bin`
   (or `.mem`). The 082 is in this
   [ecuconnections thread](https://www.ecuconnections.com/forum/viewtopic.php?t=43444).
2. Optional, the 24-pin chip (TunerPro's "87 Carrera OE USA", in
   [TunerPro's bin library](https://www.tunerpro.net/download/bins/Porsche/)).
   This chip is 4 KB: the upper half of the image only. With the 082
   already in `bin_images/dme`, make the full image from the 082's lower
   half (on Windows, use `py` in place of `python3`):

   ```sh
   python3 bin_images/rom2mem.py 24pin_chip.bin bin_images/dme/911_84USA_24pin.mem --cpu dme --lower bin_images/dme/911_87USA_082.bin
   ```

3. Start the 911's bridge from the package folder:

   ```sh
   ./run_lite.sh --variant 911      # Windows: run_lite.cmd --variant 911
   ./run_lite.sh --all              # or every car at once
   ```

Open **http://127.0.0.1:8911/?live**. The header reads **PORSCHE 911 CARRERA 3.2
DME — SIMULATION DEBUG CONSOLE**. Its snapshots, captures and logs go under
`$DMEKLR_TMP/dme_911`.

### Its images and setups

| Image | What it is |
|---|---|
| `911_87USA_082` | Bosch 0 261 200 082, a full 8 KB dump (dated 1984; the US cars kept this code). The default |
| `911_84USA_24pin` | A US 24-pin chip (4 KB, the upper half only; TunerPro calls it "87 Carrera OE USA"), run on the 082's lower half, the way the 1986 944's chip runs. It differs from the 082 in 47 calibration bytes. It is named 84USA for its idle target of 800 rpm, the earlier cars' (the 082 idles at 880) |

Two setups are built in: **911_87USA_082** and **911_84USA_24pin**. The
911 page's SETUP, LOAD .mem and COMPARE IMAGES offer only
the 911's images, and the other cars' pages never offer them: the bridge
tells a 911 image by its lower 4 KB. The '86 EUR and '86 USA chips need the
lower half of an '86 image, which isn't available yet, so they aren't
offered.

### What is different on the 911

* **An older build of the 944's program.** The same hardware use, so the
  DME model runs it unchanged, but only 182 bytes of its lower 4 KB match
  the 944 NA's, its RAM variables sit at other addresses, and some
  routines have moved.
* **The dashboard reads it by the 944's addresses.** The simulator maps the
  944's RAM addresses to the 911's (RPM 3Eh, load index 4Fh, injection time
  4A:49, spark advance 39h, and so on), so RPM, load, fuel, the ADC inputs,
  the spark advance and the idle control show correctly. Fields with no 911
  counterpart show whatever the 911 keeps at that address and **mean
  nothing**: among them the serial-diagnostic bytes and the cold-start map
  selects (25h.4 / 25h.5), which the 911 doesn't have.
* **Dwell.** The 911 counts its dwell in half-teeth before the spark, as
  the 944 does, in 36h; the dashboard shows it as the 944's 2Fh, so the
  DME OVERVIEW **DWELL** tile and the dwell charts read it (258 half-teeth
  a revolution): about 16 half-teeth (4.4 ms) at warm idle and 61 (2.4 ms)
  at 6000 rpm. SPARK DWELL (PIN 1) measures the same thing on the pin.
* **The listing.** Routines carry 944 names where the code matches and the
  911's own names elsewhere (`lambda_ctrl` at 07CAh, `main_loop` at 1E43h).
  RAM operands are named by the 944 variable the 911 keeps there, through
  the same map as the dashboard (`mov A, 3Eh` reads ENGINE_RPM_RAW). An
  address the map has no 944 variable for shows as its bare number. The
  workbook's byte_mem and bit_mem sheets list each variable at its 911
  address. The listing comes from the image's
  generated workbook, shown in the ROM row as **ASM:
  variants/911_87USA_082.xlsx** (`dme/disassemble/variants/`).
* **Three sparks a revolution and 129 teeth.** Timing is counted in the
  911's half-teeth, 360/258 degrees each.
* **The altitude / code-plug input is on ADC ch5** (the 944's is ch4). The
  simulator swaps the two for the 911, and DME OVERVIEW shows it as 14h.
* **Engine model.** Six 250 cc/min injectors, the 951's AFM, and the 944
  NA's friction and torque (the 3.2 litre displacement isn't modelled yet).
  It idles at about 860–900 rpm near its target of 880, and its rev limiter
  (A3h at 1130h) holds a full-throttle ramp at about 6500 rpm. Throttle D0h
  settles near 4800–4900 rpm.
* **Its load clamp** is at 1132h:1133h (C0h / 13h), where the 944's is at
  1173h:1174h, and its AFM tables are at 10E0h / 10E8h / 10F0h. The 911
  keeps no 16-bit load in RAM; *Load 46:47* shows the load where its clamp
  ends.

![DME OVERVIEW on the 911 at warm idle: DWELL reads its 36h](manual/911-dme-overview.png)

### How it differs from the 944

* It does not enrich at 840 rpm for poor fuel, the A/C or a failed TPS.
* The fuel quality switch trims 0, +3, +6.5 and −3.7% by position
  (repeating for 4–7), and positions 4–7 retard 2 half-teeth.
* The region plug leaves the advance unchanged at 3000 rpm; at 6500 RoW
  takes 1 half-tooth and CH 2.
* The 24-pin chip idles above its 800 rpm target, with its idle valve at
  the minimum, when idle is held at 840 rpm. Its region plug doesn't lean
  RoW / CH at 3000 rpm.

---

## 14. The BMW E30 325i

> **Known limits.** The engine model is the 944 NA's, the listing is not
> hand-annotated, and the reference sensor position comes from the ROM, not
> a car. Check results against a car before you rely on them.

The BMW E30 325i (M20B25 six, 1986–87) uses the same Bosch Motronic DME.
Its image's lower 4 KB is byte for byte the 951's and the 944 NA's; the
upper 4 KB is BMW's calibration and seven routines of its own. It runs with
no KLR, the way the 944 NA does ([section 12](#12-the-944-na-no-klr)), so
that section's notes on the page hold here too.

![The E30 325i live page at warm idle](manual/e30-live-main.png)

### Starting the E30

**Lite package.**

1. Put the E30's DME image in `bin_images/dme` as `BMW_E30_325i_081.bin`
   (or `.mem`). The 081 used in this project is `BMW_E30_081.bin` from
   [TunerPro's BMW bin library](https://www.tunerpro.net/download/bins/BMW/),
   renamed.
2. Optional, the US car: put its image there as `BMW_E30_325i_073.bin`. It
   is from
   [this ecuconnections thread](https://www.ecuconnections.com/forum/viewtopic.php?t=25547).
3. Start the E30's bridge from the package folder:

   ```sh
   ./run_lite.sh --variant e30      # Windows: run_lite.cmd --variant e30
   ./run_lite.sh --all              # or every car at once
   ```

Open **http://127.0.0.1:8325/?live**. The header reads **BMW E30 325I DME —
SIMULATION DEBUG CONSOLE**. Its files go under `$DMEKLR_TMP/dme_e30`.

| Image | What it is |
|---|---|
| `BMW_E30_325i_081` | Bosch 0 261 200 081, the ECE car with no catalyst. The default |
| `BMW_E30_325i_073` | The US car with a catalyst. Five bytes differ from the 081 |

### What is different on the E30

* **Three sparks a revolution on a 137-tooth flywheel**, split 45/46/46
  teeth, so one gap is 118.2° and the others 120.9°. `NA: [SPARK]` lines
  name the TDC A, B or C.
* **The shared code reads the BMW engine from the calibration block at
  1160h**: ref mark 4Ch half-teeth, 3 sparks a revolution, and the teeth
  between sparks. The DME's RAM layout is the 944's, so every dashboard
  field means what it says.
* **Open loop.** The 081 never calls the shared lambda routine (0A75h), so
  it runs open loop with or without an O2 sensor, and the simulator leaves
  its O2 input unplugged. The 073 doesn't call it either; how the real US
  car closes the loop is not modelled yet.
* **Engine model.** Six 152.4 cc/min injectors, all fired together once a
  revolution, the 944 NA's AFM and engine models with the E30 image's own
  AFM curve, and a high-rpm friction fitted so that full throttle reaches the
  rev limiter (A0h at 1171h, 6400 rpm). It idles near 900 rpm (the ROM's
  target is 760–880; there is no E30 idle-air model yet). Its load clamp
  is C8h.
* **The listing** is generated from the 951 workbook
  (`dme/disassemble/variants/BMW_E30_325i_081.xlsx`, shown in the ROM row
  as **ASM: variants/BMW_E30_325i_081.xlsx**): the shared lower half is
  labelled, BMW's upper half mostly is not.
* Some code the Porsche images never run is live on the E30, so the
  dead-code warnings are off.

---

## 15. Credits

This work is based on multiple public references, including
https://jhnbyrn.github.io
https://sourceforge.net/p/opendme
https://www.carpokes.com

Special thanks to users &#64;tom and &#64;johnb at Carpokes for their
contributions and feedback during development.

---

## Appendix A. Log replays

### <a id="tests-log-replay"></a>Log replays

This group holds the logs you add from your own car with **＋ ADD REPLAY…**
(951 only). See [LOG REPLAYS](#log-replays-replaying-your-own-cars-logs)
in section 2 for how to add and run one.

## Appendix B. How the closed-loop models work

In the live simulator the engine responds to the firmware: the DME's
own fuel decides the RPM, the RPM and throttle decide the air, and the
sensors report what the engine is doing.

> The models are shared with the developer's regression tests, which the lite
> package doesn't include. Names such as `cl_ramp_to_6000` or `warm_idle_5s`
> in Appendices B and C are those tests: scripted runs with a set throttle, RPM
> or fault. In live mode you set those inputs yourself.

The models live in `dme/bench/verilog/var_interrupt_gen_cl.v` (engine,
crank signals, AFM), `dme/bench/verilog/i8051_dashboard_tb.v` (DME inputs,
O2 sensor) and `klr/bench/verilog/klr_tb.v` / `knock_gen.v` (KLR inputs,
boost, knock). The numbers below are the defaults; most can be changed
with a `-D` define.

### The loop

```mermaid
flowchart TB
    DRV(["Driver<br/>Throttle Command"])

    subgraph AIR["Air Loop (TURBO_MODEL)"]
        direction LR
        TRB["Turbo<br/>Setup's Curve, Else K26/8<br/>Boost vs RPM x Throttle"]
        WG["Wastegate Limit<br/>Spring + 13 psi x CV Duty^5,<br/>Or Boost Controller Setting"]
        SPL["Spool<br/>Pressure Ahead Of Throttle<br/>Lag Shrinks With Air Flow"]
        THR["Throttle<br/>Flow x Upstream Pressure<br/>Wide Open From C8h"]
        MAN["Manifold<br/>Throttle Flow = Engine Pumping<br/>VE x Pressure x RPM"]
        TRB --> SPL
        WG -- "Caps" --> SPL
        SPL --> THR --> MAN
    end

    subgraph SENS["Sensor Models"]
        direction LR
        AFM["AFM<br/>Engine's Air Flow<br/>Car's AFM Curve"]
        MAP["MAP<br/>Manifold Pressure"]
        O2["O2 Sensor<br/>Delivered Mixture<br/>Flow-Scaled Delay"]
        AFM ~~~ MAP ~~~ O2
    end

    subgraph FW["Firmware Under Test"]
        direction LR
        DME["DME<br/>Intel 8051"]
        KLR["KLR<br/>Intel 8048"]
        DME <-- "Trigger / Full Load" --> KLR
    end

    subgraph ENG["Engine Model"]
        direction LR
        TQ["Torque Balance<br/>Once Per Rev<br/>Air-Limited Combustion"]
        RPM["RPM<br/>Rev Limiter, Optional Dyno Hold"]
        CRK["Crank Signals<br/>Speed + Reference"]
        TQ --> RPM --> CRK
    end

    DRV --> THR
    DRV --> TRB
    MAN --> AFM
    MAN --> MAP
    SENS == "Sensor Inputs" ==> FW
    KLR -- "CV Duty" --> WG
    FW == "Injector Pulse<br/>iram 4B:4A" ==> ENG
    ENG -. "RPM" .-> AIR
    ENG -. "Fuel Cut: Turbo Spools Down" .-> SPL

    classDef driver fill:#fff4d6,stroke:#c99a1e,stroke-width:2px,color:#3d2e00
    classDef air fill:#f3eafd,stroke:#7d3cc8,stroke-width:2px,color:#2b0f4a
    classDef sensor fill:#e6f2ff,stroke:#3a7bd5,stroke-width:2px,color:#0b2545
    classDef fw fill:#e9f7ec,stroke:#2e8b57,stroke-width:2px,color:#0f3d24
    classDef engine fill:#fdecea,stroke:#c0392b,stroke-width:2px,color:#4a0f0a
    class DRV driver
    class TRB,WG,SPL,THR,MAN air
    class AFM,O2,MAP sensor
    class DME,KLR fw
    class TQ,RPM,CRK engine
    style AIR fill:#faf6fe,stroke:#7d3cc8,stroke-dasharray:4 3,color:#2b0f4a
    style SENS fill:#f4f8fd,stroke:#3a7bd5,stroke-dasharray:4 3,color:#0b2545
    style FW fill:#f3faf5,stroke:#2e8b57,stroke-dasharray:4 3,color:#0f3d24
    style ENG fill:#fdf5f4,stroke:#c0392b,stroke-dasharray:4 3,color:#4a0f0a
```

Every CL test runs the air loop (`TURBO_MODEL`), as LIVE does with Turbo
Loop Control on. The throttle sets how much of the turbo's pressure reaches
the manifold, and the manifold sets how much air the engine pumps. That air
is what the AFM reads and what the torque burns, so boost reaches the DME's
fuel and the RPM, and through the RPM the turbo again. The CV wastegate,
boost controller and overboost step tests drive the pressure ahead of the
throttle with their own steps instead of the turbo curve.

### Air loop and turbo model

- **Turbo.** What the turbo could make at this RPM: the setup's turbo curve
  (its **TURBO**: K26/6, K26/8 or Evergreen Raptor), else the stock
  K26/8, scaled by the throttle from boost onset (57%) to 78.5%. The
  built-in setups run the stock car's: the K26/6 for the 1986 images, the
  K26/8 for the others. With the wastegate shut they make at most 18 and
  20 psi (estimates; the KLR holds a healthy car far under that). The
  `KLR: [CVWG]` lines log it as `turbo=` (psi) and `turbo_model=`.
- **Wastegate.** The pressure where the wastegate opens: the spring (7 psi,
  or the setup's) plus 13 psi times the fifth power of the KLR's cycling valve open duty (fitted
  to the KLR's own duty map, which holds ~10.4 psi at 74 to 85 % open). With
  a boost controller instead, the controller's setting, never below the
  spring; the CV is then out of the loop. The turbo aims at the lower of
  the two (`wastegate limit=`, `wastegate open=` in the log).
- **Spool.** The pressure ahead of the throttle closes on that aim with a
  time constant that shrinks as the engine's air flow grows (fitted to the
  Raptor log, 1.85 s at 87 g/s), between 0.3 and 4 s. In a
  fuel cut the turbo has no exhaust energy and falls to 1 bar in about 150 ms.
- **Throttle.** It passes the AFM curve's flow for its position, times the
  upstream pressure over 1 bar, choked until the manifold reaches 0.528 of
  upstream. Past boost onset (77h) it blends to fully open by C8h, as a
  butterfly's flow saturates well before its last few degrees.
- **Manifold and engine.** The manifold pressure is where the throttle's
  flow equals what the engine pumps: VE x pressure / (R T) x 2.479 L x
  RPM / 120, with VE = 0.797 + 0.238 ln(P / 100 kPa), solved every 1 ms. The
  MAP sensor reads it, and the AFM reads the flow through the car's AFM
  curve (counts = -44.30 + 48.88 ln(g/s)).
- **Dyno.** `CL_DYNO_RPM` holds the engine at a set RPM, as an engine dyno's
  absorber would: it takes the torque that would carry the engine past that
  speed. The CV, boost controller, 4500, 5000 and 3000 step-down tests use it.

### Engine (RPM)

Once per crank revolution, on the reference pulse, the model does a
torque balance:

- **Fuel.** It reads the pulse width the firmware just computed
  (iram 4B:4A). If nothing was injected since the last update (fuel cut,
  iram 23h bit 5, or the rev limiter skipping the injection) the fuel is 0.
- **Combustion** is air-limited. The fuel the cylinder's air could burn at
  stoich is the firmware's own load per stroke (iram 46:47) times 1.025. The
  burned fuel is the smaller of that and the injected fuel, so fuel past
  stoich (full-load enrichment, a rich mixture) adds no torque, and a lean
  mixture loses torque. At altitude the air is scaled down further for the
  thinner air.
- **Friction** is a base value, plus a term that rises with RPM squared,
  plus a cubic term above 4000 rpm, plus extra load when the AC is on. These
  were fitted to three settled operating points (idle, about 2850 rpm and
  about 6650 rpm), which is what makes the engine settle at a speed for a
  given throttle instead of climbing to the limiter.
- **RPM** changes by combustion minus friction, divided by an inertia
  factor, and is clamped between 400 rpm (stall) and 6800 rpm (rev limiter,
  or `CL_RPM_MAX`).

Before the firmware reports engine sync (iram 21h bit 0) RPM is held at
idle. `cl_cold_start` instead ramps from cranking speed up to idle so the
firmware sees a real crank.

### Crank signals

From the current RPM the model generates the two crank inputs the real
car has: the **speed sensor** (flywheel teeth, to DME P3.3/INT1) and the
**reference sensor** (once per rev, to P3.2/INT0). The tooth period follows
RPM, so everything timed off the crank (ignition, injection, dwell) moves
with it. Fault tests stop, short or remove these signals at a set time.

### DME inputs

| Input | How it's modelled |
|---|---|
| **AFM** (ADC ch0) | The engine's air flow from the air loop above, through the car's AFM curve, so boost raises it. The throttle command steps at 2 s in the ramp tests. Idle tests: throttle closed, the AFM at the idle base plus the idle valve's bypass air. The 944 NA, E30 and 911 have no air loop: their AFM follows the throttle about 250 ms behind |
| **Throttle switch** (ch6) | Closed (0x99, about 3.0 V) when the throttle is at idle; off-idle or full-load levels when it opens. The KLR's full-load line reaches ch6 through the real board's RC filter (about 4.7 ms) |
| **Battery** (ch1) | Fixed at 0xD8 unless a test lowers or disconnects it |
| **Air temp / coolant** (ch2 / ch3) | Fixed raw sensor values for the test (warm: coolant 0x31 ≈ 85 °C, air 0x9E ≈ 20 °C); the firmware linearises them |
| **Altitude / region plug** (ch4) | Fixed (0xF8 = US, sea level; the RoW region plug gives 0x99, see `idle_region_row`). At altitude the AFM reads flow × √(air density), as a flap meter does |
| **Pin 28** (ch5) | 0x00: the harness grounds DME pin 28, the low end of the board's 2.2k pull-up (R681). The firmware keeps it in 15h and takes the alternate idle-valve path only when it reads 0x80 or more; the `pin28_open` test models the pin left open (0xE2) |
| **Fuel quality** (ch7) | Fixed per test (the FQS0 to FQS7 positions) |
| **O2 sensor** (P1 comparators) | Follows the mixture the firmware actually delivers: injected fuel ÷ load, rich above 1.025. The result passes through 150 ms of exhaust delay and a 30 ms sensor lag between 100 mV (lean) and 850 mV (rich), then the two comparators at 450 and 550 mV. With no injection the exhaust reads lean. This lets the lambda integrator (iram 1Bh) cycle around stoich as on the car |
| **AC, cat** (T1, T0) | On/off per test, or switched at set times in the condition-cycle tests |

### KLR inputs

| Input | How it's modelled |
|---|---|
| **Crank trigger** (`trigger_in`) | The DME's KLR ignition output, which resets the KLR CPU every cycle, as on the car |
| **DME ignition** (`ign_in`) | The DME's tach pulse |
| **Throttle angle** (ch7) | Follows the throttle (the AFM without the idle valve's bypass air), clamped at the sensor's legal maximum 0xDB, and ratiometric to the TPS supply (ch3, normally 0xFF) |
| **Battery** (ch1) | Fixed at 0xD8 unless a test lowers or disconnects it |
| **MAP / boost** (ch4) | The manifold pressure from the air loop above: vacuum behind a part-open throttle (about 42 kPa at warm idle), the turbo's pressure, less the throttle's small loss, once it is open. The CV wastegate, boost controller and overboost step tests set the pressure ahead of the throttle with their own steps |
| **Knock** (ch5, ch0) | `knock_sum` (ch5) is the knock comparator: a base sensor level, raised when the KLR's own self-test fires or a knock test injects pulses. `knock_noise` (ch0) is a rolling average of the sensor level, the KLR's noise reference |
| **Full load** (P1.5 out) | The KLR's WOT flag to the DME. It pulses high on every KLR reset, as the real port floats high, and the DME's RC filter averages that out |

### Live mode

The live simulator runs the same closed-loop model. The controls on the
main page override single inputs (throttle, RPM, boost, battery and so on);
an input left on **auto** follows the model. With [Turbo Loop
Control](#turbo-loop-control) off, the air loop doesn't run: the boost is the
KLR's own boost table and the AFM follows the throttle. Pinning RPM replaces the torque
balance's result, so the engine holds that speed whatever the fuel is.

### Limits

The models are fitted to a handful of settled operating points, not to a
full engine map. Targets between those points (for example
`cl_ramp_to_4500` and `cl_ramp_to_5000`) were tuned by trial runs, so check
the settled RPM in the log rather than assuming the target. Fuel-quality
positions change the firmware's fuel and timing but not the engine model's
torque, since the 951's fuel-quality plug selects octane rather than energy.

## Appendix C. DME Schematics

Two sheets of the Bosch 951 ML3.1 (1988) Motronic DME, Bosch number
0 261 200 075, Porsche number 951.618.121.08. Click a sheet to open it at
full size. The blue labels and the "SCH error" notes were added to these
copies by hand; they are not part of the Bosch drawing.

### Page 1: analog part

[![DME schematic page 1, analog part: system connector, input conditioning and output drivers](manual/dme-schematic-analog.png)](manual/dme-schematic-analog.png)

The 35-pin system connector on the left and the V1.x links to the digital
sheet on the right. In between are the input conditioning (airflow, O2,
temperature, speed and reference sensors, throttle and full-load inputs),
the 5 V regulator (L4705), and the power output stages: the idle control
valve open and close drivers, the DME relay, the injector driver (S400) and
the ignition coil driver, plus the tach and KLR trigger outputs.

### Page 2: digital part

[![DME schematic page 2, digital part: 8051 CPU, ADC0809 and EPROM](manual/dme-schematic-digital.png)](manual/dme-schematic-digital.png)

The 8051 CPU (S700, 6 MHz crystal) with its 74LS373 address latch (S702)
and 2764 EPROM (S701), the ADC0809 8-channel A/D converter (S703), the
speed and reference-mark sensor conditioning (S100), the CD4049 output
buffers, and the LM139 comparators for reset and the diagnostic input. The
V2.x pins on the left join the analog sheet. The ADC channels, as labelled
on this sheet:

| ADC input | Signal |
|---|---|
| IN0 | Air Flow Sensor 2 |
| IN1 | 12 V pull-up |
| IN2 | Air Flow Sensor 1 |
| IN3 | Cylinder head temperature |
| IN4 | Altitude correction |
| IN5 | Ground |
| IN6 | Throttle idle |
| IN7 | Fuel quality |

## Appendix D. Engine model defaults

These are the values the simulated engine and its sensors use when a run
sets nothing else. Each one is a `-D` define (or a `localparam`) in the file
named, so a test can override most of them. How the pieces fit together is in
[Appendix B](#appendix-b-how-the-closed-loop-models-work).

### AFM

The AFM (DME ADC ch0) has a different source depending on the kind of run:

| Builds | Input | AFM output (ADC counts) | Source |
|---|---|---|---|
| Open loop (`ramp_to_*`, idle and fault tests) | The scripted RPM ramp | Straight line from 40 (0x28, 0.78 V) at 840 rpm to 235 (0xEB, 4.60 V) at 6500 rpm, clamped outside that range | `var_interrupt_gen.v`, `afm_calc` |
| Closed-loop ramps (`cl_ramp_to_*`, `overrun_cutoff`) and live mode | The driver's throttle command (`AFM_CL_TARGET`, pressed at 2.0 s) | The throttle's own path, 250 ms later | `i8051_dashboard_tb.v`, `AFM_CL_RAMP` |
| Closed-loop idle (`cl_warm_idle`, `cl_cold_start`, AC and ISV tests) | The engine model's RPM | Log curve from 40 at 840 rpm up to 216 (0xD8), then 235 at 6818 rpm, plus the idle valve's bypass air | `var_interrupt_gen_cl.v`, `afm_calc` |

In the closed-loop ramps the throttle (`afm_wiper_ramp`, which is also the
KLR's throttle angle) and the AFM (`afm_cl`) both move 1 count every
1.42 ms (`AFM_CL_STEP_NS` = 1,420,454 ns), so a full swing from idle to
0xD8 takes about 0.25 s. The AFM starts that same swing 250 ms after the
throttle (`AFM_LAG_NS`), as the air takes time to follow the throttle plate.
`cl_ramp_to_6000_BOOST`, `cl_ramp_to_6000_BOOST_LOW` and `cl_wot_3000_BOOST_ZERO` slow both to 28.4 ms per count.

[![cl_ramp_to_6000: the throttle command steps at 2.0 s, the throttle ramps to 0xD8 in 0.25 s, the AFM follows 250 ms later](manual/cl-afm-lag.png)](manual/cl-afm-lag.png)

On top of any of these, the sensor reading is shifted for altitude (flow ×
√density, −3 counts at the default `ALT_DENSITY_X1000` of 880 when the
altitude switch reads high) and, during an overrun fuel cut in the combined
DME+KLR build, for the falling RPM and boost.

### Injectors

The injectors are rated 384 cc/min at 3 bar. The car's fuel pressure
regulator holds 2.5 bar, and flow goes with the square root of pressure, so
they deliver

New flow = 384 × √(2.5 / 3.0) ≈ 350.5 cc/min (about 5.84 cc/s).

The simulation itself doesn't use this figure. It never turns the pulse
into a fuel mass: the torque balance compares the firmware's pulse width
with the firmware's own load (air per stroke), both in the same 2 µs timer
counts, so only the ratio matters. The flow rate is here to turn a pulse
width into fuel by hand.

| Setting | Default | Where |
|---|---|---|
| Injector flow | 384 cc/min at 3 bar, 350.5 cc/min at the 2.5 bar regulator pressure | car (not used by the model) |
| Pulse width | iram 4B:4A, in 2 µs Timer 0 counts | firmware |
| Dead time | 5 × iram 54h counts, added by the firmware before loading Timer 0 | firmware |
| Injection rate | Once per crank revolution | firmware (`fire_inj`) |
| Over-length warning | A `[WARN] INJ PW` line when pulse + dead time is longer than one revolution | `i8051_dashboard_tb.v` |
| Stoich ratio | 1.025: the pulse (4B:4A) that the load (46:47) can burn completely | `CL_STOICH_X1000` = 1025 |
| Fuel to torque | 14 torque units per ms of burned pulse | `CL_FUEL_SCALE` = 14 |

For example, `warm_idle_5s` settles with 4B:4A = 1134 (2.27 ms) and
54h = 0x27 (0.39 ms of dead time), so the injectors open for 2.66 ms per
revolution. The dead time only covers the time the injector takes to open,
so the fuel comes from the 2.27 ms: 5.84 cc/s × 2.27 ms ≈ 0.0133 cc
(13.3 mm³) per injector per revolution.

### Engine

| Setting | Default | Define |
|---|---|---|
| Idle speed (before engine sync, and the crank target) | 840 rpm | `CL_RPM_TARGET` |
| Stall floor | 400 rpm; an engine that loses the KLR's sparks (951) stops there | `CL_RPM_MIN`, `no_spark` |
| Rev limit | 6800 rpm | `CL_RPM_MAX` |
| Inertia (divides each revolution's net torque) | 3 | `CL_INERTIA` |
| Friction, base | 26 | `CL_FRICTION` |
| Friction, RPM term | rpm² ÷ 1,247,000 | `CL_FRICTION_RPM2_DIV` |
| Friction, high-RPM term | (rpm − 4000)³ ÷ 245,000,000, above 4000 rpm only | `CL_FRICTION_HIGHRPM_THRESHOLD`, `CL_FRICTION_CUBIC_DIV` |
| AC compressor load | 4 (about 50 rpm of droop at idle) | `CL_AC_TORQUE` |
| Cranking (`cl_cold_start` only) | 100 rpm up to idle over 30 s | `CL_RPM_CRANK_START`, `CL_RPM_CRANK_RAMP_NS` |
| Idle valve air | 15 AFM counts per 10 % of duty above 31 %, averaged over 200 ms | `CL_ISV_AIR_GAIN`, `CL_ISV_REF_PCT10`, `CL_ISV_WIN_NS` |
| Flywheel | 132 teeth; the reference pulse is low for 87 teeth and high for 45 | `var_interrupt_gen_cl.v` |
| Open-loop RPM ramp | `RPMSTART` to `RPMEND` in 200 steps over `RPM_RAMP_PCT` % of `SIM_TIME` | `var_interrupt_gen.v` |

### Sensors

| Input | Default | Define |
|---|---|---|
| Battery (DME ch1, KLR ch1) | 0xD8 | `_BATTERY` |
| Coolant (ch3) | 0x31, about 85 °C | `WARM_COOLANT_RAW` |
| Air temperature (ch2) | 0x9E, about 20 °C | `WARM_AIRTEMP_RAW` |
| Altitude switch / region plug (ch4) | 0xF8: US, sea level. RoW plug: 0x99 | `_ALTITUDE` |
| Code plug (T0) | 0: open (US, RoW). `CODE_PLUG` closes it (California/Japan, Switzerland/Sweden) | `CODE_PLUG` |
| Air density at altitude | 0.88 of sea level (about 1000 m) | `ALT_DENSITY_X1000` |
| Fuel quality (ch7) | 0x00, position 0 | `_FUEL_QUAL` |
| Throttle switch at idle (ch6) | 0x99, about 3.0 V | `TPS_IDLE_ADC` |
| O2 sensor | Rich above 1.025, 150 ms of exhaust delay, 30 ms sensor lag | `O2_STOICH_X1000`, `O2_DELAY_MS`, `O2_TAU_MS` |
| Boost | 500 ms spool lag, 150 ms spool-down in a fuel cut | `klr_tb.v`, `BOOST_CUT_TAU_MS` |

---

Copyright 2026 Michael Whalen. No affiliation with Dr. Ing. h.c. F. Porsche AG, BMW AG, Robert Bosch GmbH or any of their affiliates.
