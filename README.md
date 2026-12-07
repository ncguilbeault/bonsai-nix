# Bonsai - Nix Flake

A Nix flake that installs [Bonsai-rx](https://bonsai-rx.org/) on Linux and macOS via a patched Wine build.

## What it provides

- `packages.bonsai` — the `bonsai` launcher, the `bonsai-setup` helper (auto-initializes the Wine prefix and installs Bonsai on first run) and `bonsai-wine`, which runs a command (`winecfg`, `winetricks`, `wine ...`) with the patched Wine against that prefix. The Wine tools themselves are not put on `PATH`.
- `packages.wine` — a patched WineHQ build (default: 11.0, `wow-full`) exposed via shell shims, with a `winetricks` shim and matching shims for `wine`, `wine64`, `wineboot`, `wineserver`, `winecfg`, `regedit`, `wineconsole`, `msiexec`, `winefile`, `notepad`, `uninstaller`, `winedbg`. It sets no `WINEPREFIX`, so Wine's own default prefix applies.
- `packages.bonsai-cuda` — the same launcher with [nvidia-libs](https://github.com/SveSop/nvidia-libs) (CUDA, NVML, NVENC/NVDEC, OptiX, NvAPI) and the Windows CUDA toolkit runtime DLLs bootstrapped into the Wine prefix on first run.
- `packages.nvidia-libs` — the unpacked nvidia-libs release bundle (useful on its own for other prefixes).
- `packages.cuda-redist` — the Windows CUDA runtime and cuDNN DLLs collected from NVIDIA's official redistributable archives.
- `packages.bonsai-python` / `packages.bonsai-cuda-python` — the same launchers with a python.org Windows Python installed into the Wine prefix on first run, for `Bonsai.Scripting.Python`.
- `packages.python-installer` — the fetched python.org amd64 installer (useful on its own for other prefixes).
- `homeManagerModules.bonsai` — a Home Manager module exposing `programs.bonsai`. Adds the resolved package to `home.packages`.
- `nixosModules.bonsai` — a NixOS module exposing the same `programs.bonsai` interface. Adds the resolved package to `environment.systemPackages` for a system-wide install.

Both modules share a common backbone (`nix/common.nix`) that declares submodule options under `programs.bonsai.wine` (version, sha256, variant, mirror, patches, replaceUpstreamPatches, withWinetricks, extraEnv, winePrefixes, prefixName), `programs.bonsai.bonsai` (version, sha256, mirror, prefixName, wineArch, winetricksVerbs, winetricksArgs, winetricksMarkerTag, windowsVersion, installerArgs, extraEnv, bundleWine, winePrefixes) `programs.bonsai.nvidiaLibs` (enable, version, sha256, mirror), `programs.bonsai.cudaRuntime` (enable, package) and `programs.bonsai.python` (enable, version, sha256, mirror, installerArgs, packages), plus an `installWine` toggle declared by each install-site wrapper.

## Quick start

Install into your profile:

```sh
nix profile install github:ncguilbeault/bonsai-nix
bonsai
```

On a prefix that is not set up, `bonsai` runs `bonsai-setup` and exits without starting Bonsai, since the Bonsai installer offers to launch it when it finishes; on a prefix that is set up, `bonsai` starts Bonsai. The setup boots a Wine prefix at `~/.local/share/wineprefixes/wine-bonsai`, applies winetricks (`dotnet48 allfonts gdiplus`), and runs the Bonsai setup installer. Per-step markers in the prefix (`.bonsai-booted`, `.bonsai-winetricks-<tag>`, `.bonsai-installed-<version>`) make the setup idempotent. If something fails during the first installation, delete the wine prefix and try running the setup again.

`WINEPREFIX` overrides the prefix location for `bonsai`, `bonsai-setup` and `bonsai-wine`.

`bonsai-wine <command> [args...]` runs a command in the environment the launcher uses: the same prefix and `WINEARCH`, with the release's Wine tools first on `PATH`. Use it to run `winecfg`, `regedit`, `winetricks`, etc. against the Bonsai prefix:

```sh
bonsai-wine winecfg
bonsai-wine winetricks corefonts
bonsai-wine wine reg query 'HKCU\Software\Wine\X11 Driver'
```

`packages.wine` is the same Wine build on its own. It has no default prefix, so its commands act on Wine's default prefix (`~/.wine`) unless `WINEPREFIX` is set:

```sh
nix run github:ncguilbeault/bonsai-nix#wine -- winecfg
```

## Wine workarounds

`bonsai-setup` sets `UseEGL=N` under `HKCU\Software\Wine\X11 Driver` in the prefix. Wine >= 10.17 implements WGL through EGL in the X11 driver by default, and on the NVIDIA proprietary driver the EGL path exposes no pixel formats that OpenTK accepts, so Bonsai.Shaders window creation fails with `The requested GraphicsMode is not supported` ([opentk/opentk#523](https://github.com/opentk/opentk/issues/523)). Forcing the deprecated GLX backend restores a working format list. This is a temporary workaround; drop it once Wine's EGL path works on the NVIDIA driver. The value is set on every run of `bonsai-setup`, and can be set by hand:

```sh
bonsai-wine wine reg add 'HKCU\Software\Wine\X11 Driver' /v UseEGL /t REG_SZ /d N /f
```

### Windows version

`bonsai-setup` sets the Windows version the prefix reports to Windows 10 (`winecfg /v win10`) on every run, after winetricks. The `dotnet48` winetricks verb leaves the prefix reporting Windows 7, which installers that require a later Windows, such as python.org's, refuse. In the modules the version is `programs.bonsai.bonsai.windowsVersion`, a winecfg version name; `null` leaves the prefix's version as it is. It can be changed by hand with `bonsai-wine winecfg /v <version>`, until the next run of `bonsai-setup`.

## CUDA support (nvidia-libs)

The `-cuda` package variants (and the `programs.bonsai.nvidiaLibs.enable` module option) bundle the prebuilt [nvidia-libs](https://github.com/SveSop/nvidia-libs) release, which provides `nvcuda`, `nvml`, `nvcuvid`/`nvencodeapi`, `nvoptix` and `nvapi` for Wine.

```sh
nix profile install github:ncguilbeault/bonsai-nix#bonsai-cuda
# or via the modules:
# programs.bonsai.nvidiaLibs.enable = true;
```

`bonsai-setup` installs the libraries into the prefix the same way upstream's `setup_nvlibs.sh` does: a `native` DLL override plus a symlink into `system32`/`syswow64` for each DLL, followed by a prefix update so Wine picks up NVML from `WINEDLLPATH`. The symlinks point into the Nix store, and a version-tagged marker (`.bonsai-nvlibs-<version>`) re-runs the step (re-pointing the symlinks) when the nvidia-libs version changes. At run time `bonsai`, `bonsai-setup` and `bonsai-wine` export `WINEDLLPATH` (for NVML) and, where `/run/opengl-driver/lib` exists (NixOS), prepend it to `LD_LIBRARY_PATH` so the Wine-side libraries can `dlopen` the host driver's `libcuda.so.1`, `libnvcuvid.so.1` and `libnvidia-encode.so.1`. The Wine packages carry no NVIDIA environment, so a Wine command that needs these libraries is run through `bonsai-wine`.

nvidia-libs only covers the driver-level libraries. Applications built on the CUDA *toolkit* — for example ONNX Runtime's CUDA execution provider — additionally expect the toolkit runtime DLLs (`cudart64_*`, `cublas64_*`, `cublasLt64_*`, `cufft64_*`, `curand64_*`, `nvrtc64_*`, `cudnn64_9` and its `cudnn_*` sublibraries), which on Windows every application must ship or install separately. The `bonsai-cuda` variant therefore also installs `packages.cuda-redist` into the prefix: the DLLs are collected from NVIDIA's official redistributable archives (component versions and hashes pinned in `nix/cuda-redist.nix`, defaulting to CUDA 12.x + cuDNN 9, ~2.6 GB installed) and symlinked into `system32` under a `.bonsai-cuda-redist-<version>` marker. No DLL overrides are needed for these since Wine has no builtins for them. In the modules this is `programs.bonsai.cudaRuntime.enable`; the component set can be swapped via `programs.bonsai.cudaRuntime.package` (e.g. for a CUDA 13 ONNX Runtime build).

Requirements: the proprietary NVIDIA driver on the host (branch 580+ recommended by upstream) and an x86_64 Linux host. The cuda variants are not exposed on aarch64-linux, since CUDA cannot function under FEX emulation (the emulated x86_64 Wine process cannot load the host's aarch64 driver libraries), nor on macOS, where the Linux driver libraries that nvidia-libs dlopens do not exist.

## Python in the prefix (Bonsai.Scripting.Python)

The `-python` package variants (and the `programs.bonsai.python.enable` module option) run the official python.org Windows installer inside the prefix on first run, unattended (`/quiet InstallAllUsers=1 PrependPath=1 Include_test=0 Include_launcher=0` by default). This installs to `C:\Program Files\Python<XY>` and prepends it to the system `PATH` in the prefix registry, which is how `Bonsai.Scripting.Python` finds the runtime when `PythonHome` is left empty: it searches `PATH` for `python.exe` and derives the DLL name (`python312.dll`) from the install directory's leaf name. Keep `InstallAllUsers=1` and `PrependPath=1` if you change `installerArgs`. The installer requires Windows 8.1 or later; see [Windows version](#windows-version). The default is Python 3.12.10, the last 3.12 release with Windows binaries; pythonnet 3.0.5 (used by Bonsai.Scripting.Python) supports 3.7 through 3.13.

```sh
nix profile install github:ncguilbeault/bonsai-nix#bonsai-python
# or via the modules:
# programs.bonsai.python.enable = true;
# programs.bonsai.python.packages = [ "numpy" ];
```

The step runs under a `.bonsai-python-<version>` marker, so bumping `version` (and `sha256`) installs the new release next to the old one. `packages` is a list of pip requirement specifiers installed afterwards with the prefix's `python -m pip`; it runs under a marker keyed on the list, so editing the list re-runs pip. The prefix's Python is also reachable from the shell through the wine shim:

```sh
bonsai-wine wine python -m pip install numpy
```

## macOS

The flake exposes `x86_64-darwin` and `aarch64-darwin` outputs for the non-cuda packages. Wine has no native arm64 macOS build, so on Apple Silicon the flake reuses the `x86_64-darwin` Wine build, whose binaries run transparently under Rosetta 2. Building (or substituting) that package on an Apple Silicon machine requires Rosetta to be installed (`softwareupdate --install-rosetta`) and `extra-platforms = x86_64-darwin` in `nix.conf`. Only the `full` wine variant is available on macOS; `waylandFull` is Linux-only, as are the NixOS module and the `-cuda` packages.

## Patching Wine

Drop one or more `.patch` files into `patches/` (or anywhere reachable) and pass them via the module option. Patches are appended to the upstream Wine patch list by default; set `replaceUpstreamPatches = true` to fully replace them.

```nix
programs.bonsai.wine.patches = [ ./patches/fix-my-bug.patch ];
```

## Home Manager (per-user install)

```nix
{
  inputs.bonsai-nix.url = "github:ncguilbeault/bonsai-nix";

  # in your home configuration:
  imports = [ inputs.bonsai-nix.homeManagerModules.bonsai ];
  programs.bonsai = {
    enable = true;

    wine = {
      variant = "wow-full";
      patches = [ ./patches/fix-my-bug.patch ];
    };

    bonsai = {
      version = "2.9.0";
      winetricksVerbs = [ "dotnet48" "allfonts" "gdiplus" ];
    };
  };
}
```

## NixOS module (system-wide install)

```nix
{
  inputs.bonsai-nix.url = "github:ncguilbeault/bonsai-nix";

  # in your system configuration:
  imports = [ inputs.bonsai-nix.nixosModules.bonsai ];
  programs.bonsai = {
    enable = true;

    wine.patches = [ ./patches/fix-my-bug.patch ];
    bonsai.winetricksVerbs = [ "dotnet48" "allfonts" "gdiplus" ];
  };
}
```

This puts `bonsai`, `bonsai-setup`, `bonsai-wine` and the patched `wine`/`winecfg`/`regedit`/etc. on every user's `PATH`. The Wine prefix itself remains per-user (stateful, created under each user's `$HOME` by `bonsai-setup`), so each user gets their own prefix.

The HM and NixOS modules expose the same `programs.bonsai` interface — pick one based on whether you want a per-user or system-wide install. Don't import both into the same evaluation.

See `nix/common.nix` for the full option set and defaults.

## Layout

```
flake.nix             # inputs, packages, homeManagerModules, nixosModules
patches/              # drop wine .patch files here
nix/
  wine.nix            # WineHQ tarball override + shell shim wrappers
  bonsai.nix          # installer fetch + bonsai-setup / bonsai / bonsai-wine scripts
  nvidia-libs.nix     # SveSop/nvidia-libs release bundle (CUDA support)
  cuda-redist.nix     # Windows CUDA/cuDNN runtime DLLs from NVIDIA redist archives
  common.nix          # programs.bonsai options + package construction
  hm-module.nix       # Home Manager wrapper (writes home.packages)
  nixos-module.nix    # NixOS wrapper (writes environment.systemPackages)
```

## Installing from Binary Cache

This procedure builds the `bonsai` package into a signed binary cache on a USB drive, from which another x86_64-linux machine installs it without building. The examples use `/dev/sda` for the drive and `/run/media/$USER/BONSAI-NIX` for its mount point.

### Step 1 — build

Build before touching the drive, so that a failed build does not leave it wiped. This is the slow step.

```shell
nix build github:ncguilbeault/bonsai-nix#bonsai --out-link ~/bonsai-cache
nix path-info -Sh ~/bonsai-cache
```

### Step 2 — signing key (once, reuse for every drive)

Keep the secret key off the drives. Regenerating it invalidates drives made with the old key.

```shell
mkdir -p ~/.keys
nix-store --generate-binary-cache-key bonsai-usb-1 ~/.keys/bonsai-usb.sec ~/.keys/bonsai-usb.pub
chmod 600 ~/.keys/bonsai-usb.sec
cat ~/.keys/bonsai-usb.pub
```

### Step 3 — find the drive, wipe it and repartition

List the drives visible on the system and identify the USB drive. Every later step uses its device path, and the wrong path destroys the data on another drive.

```shell
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,LABEL,MOUNTPOINT,TRAN,RM,MODEL,SERIAL
```

Unmount the drive if it is mounted (no root needed):

```shell
udisksctl unmount -b /dev/sda1
```

Confirm the device once more, then wipe and partition it:

```shell
lsblk -o PATH,SIZE,TRAN,RM,MODEL,SERIAL /dev/sda   # CONFIRM CORRECT DRIVE

sudo wipefs -a /dev/sda
sudo sfdisk /dev/sda <<'EOF'
label: gpt
start=1MiB, type=EBD0A0A2-B9E5-4433-87C0-68B6B72699C7, name="bonsai-cache"
EOF
sync && sudo udevadm settle
```

The Microsoft-basic-data type GUID is what makes the partition recognisable on Windows and macOS as well as Linux.

### Step 4 — format exFAT

Format using `mkfs.exfat`. The label is capped at 11 characters, hence BONSAI-NIX:

```shell
MKFS="$(nix build --no-link --print-out-paths 'nixpkgs#exfatprogs^out')/bin/mkfs.exfat"
sudo "$MKFS" -L BONSAI-NIX /dev/sda1
sync && sudo udevadm settle
```

### Step 5 — mount and copy the closure

```shell
udisksctl mount -b /dev/sda1

nix copy \
  --to "file:///run/media/$USER/BONSAI-NIX/bonsai-cache?compression=zstd&secret-key=$HOME/.keys/bonsai-usb.sec" \
  github:ncguilbeault/bonsai-nix#bonsai
```

### Step 6 — ship the public key and instructions alongside it

```shell
cp ~/.keys/bonsai-usb.pub "/run/media/$USER/BONSAI-NIX/"

cat > "/run/media/$USER/BONSAI-NIX/README.md" <<EOF
# Bonsai binary cache (x86_64-linux)

Prebuilt closure for \`github:ncguilbeault/bonsai-nix#bonsai\`, for x86_64-linux only.

Public key: $(cat ~/.keys/bonsai-usb.pub)

## Install

Run from the root of this drive, as root or as a user listed in Nix's \`trusted-users\`. A non-trusted user's \`--extra-substituters\` is ignored silently and the package is rebuilt from source.

    nix profile install github:ncguilbeault/bonsai-nix#bonsai \\
      --extra-substituters "file://\$(pwd)/bonsai-cache" \\
      --extra-trusted-public-keys "$(cat ~/.keys/bonsai-usb.pub)"
EOF
```

### Step 7 — flush and eject

exFAT writes are heavily buffered; skipping the sync risks a truncated cache. This step can take some time.

```shell
sync
udisksctl unmount -b /dev/sda1
udisksctl power-off -b /dev/sda
```
