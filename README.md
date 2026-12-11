# renoir-6.12-kernel

Linux **6.12** for the **Xiaomi Mi 11 Lite 5G** (codename
`renoir`, Snapdragon 780G, SM7350).

This is Qualcomm's modern 6.12 kernel platform (`KERNEL.PLATFORM.5.0` on
Google's `android16-6.12`, Linux 6.12.97 LTS) adapted for the Xiaomi Mi 11 Lite 5G.
It bridges modern 6.12 GKI kernel features with Renoir's native hardware (Samsung K9
90Hz AMOLED display, Cirrus Logic dual smart amplifiers, and hardware MicroSD storage).

## Highlights & Features
* **Kernel Baseline:** Linux 6.12.97 LTS (AOSP Generic Kernel Image)
* **Root & Stealth:** Built-in **BakaSU v4.2.0** + **SuSFS v2.4.0** inline hook stealth engine
* **MicroSD Storage:** Built-in hardware CMD48 bypass in `sd.c` with continuous slot power hold
* **Display:** Native Samsung K9 AMOLED 90Hz and 60Hz DSI command-mode profiles
* **Xiaomi Compatibility:** 5.4-era TrustZone and QSEECom ioctl bridges for full data decryption

## Hardware Support Status (Xiaomi Mi 11 Lite 5G)

| Hardware Subsystem | Driver / Mechanism | Status |
|---|---|---|
| **Display** | Samsung K9 AMOLED 90Hz & 60Hz DSI Command-Mode (`dsi-panel-k9-*`) | Supported |
| **Storage (UFS)** | Qualcomm UFS 2.2 Host Controller (`ufs-qcom.ko`) | Supported |
| **Storage (MicroSD)** | Qualcomm SDHCI v5 with CMD48 bypass & `broken-cd` power hold (`sdhc_2`) | Supported |
| **Audio** | Cirrus Logic Smart Amps on LPASS SLIMbus with Dolby Atmos offload | Supported |
| **Root & Stealth** | BakaSU v4.2.0 + SuSFS v2.4.0 GKI inline hook engine | Integrated |
| **Power & Battery** | Xiaomi QTI Battery Charger with thermal fuel gauge | Supported |
| **Touch** | FocalTech & Goodix Dual Panel TLMM Interrupts with DT2W | Supported |
| **USB** | Qualcomm DWC3 SuperSpeed controller with Type-C MTP | Supported |
| **Wi-Fi & Bluetooth** | Qualcomm WCN6750 / QCA6490 over PCIe bus | Supported |
| **Decryption** | 5.4-era TrustZone and QSEECom ioctl bridges for FBE v2 | Supported |

## Repository Architecture

| Path | Component | Description |
|---|---|---|
| `kernel_platform/common` | Linux 6.12.97 LTS | Core Android GKI kernel with BakaSU, SuSFS, and CMD48 bypass |
| `kernel_platform/soc-repo` | Qualcomm SoC Platform | Qualcomm Lahaina/Shima chipset drivers (SPMI, RPMh, LLCC) |
| `kernel_platform/qcom/opensource/devicetree` | Devicetrees | Renoir board overlay (`renoir-overlay.dtso`) and Shima base |
| `vendor/display-drivers` | Display Techpack | Qualcomm SDE 7.2 display engine and DSI DRM controller (`msm_drm.ko`) |
| `vendor/audio-kernel` | Audio Techpack | Qualcomm LPASS audio and SLIMbus endpoints |
| `vendor/camera-kernel` | Camera Techpack | Qualcomm Camera IOT kernel drivers |
| `vendor/wlan` | Wi-Fi Techpack | Qualcomm QCA CLD 3.0 wireless driver |
## Building

Run these in order on Linux. Both this repository and the scripts in
[redwood-6.12](https://github.com/suvojeet-sengupta/redwood-6.12) are private,
so log in first with an account that can read them (`gh auth login`, then
`gh auth setup-git`).

**1. Install the tools.** On Debian or Ubuntu:

```bash
sudo apt install -y git python3 curl lz4 cpio zip kmod binutils
```

```bash
mkdir -p ~/.bin && curl -fsS https://storage.googleapis.com/git-repo-downloads/repo -o ~/.bin/repo && chmod +x ~/.bin/repo
```

```bash
export PATH=~/.bin:$PATH
```

**2. Get the sources.** They must be in these two paths:

```bash
git clone https://github.com/suvojeet-sengupta/redwood-6.12-kernel ~/redwood-6.12-kernel
```

```bash
git clone https://github.com/suvojeet-sengupta/redwood-6.12 ~/redwood-6.12
```

**3. Add the build system and compilers** from Qualcomm's manifest. `common`,
`qcom` and `soc-repo` stay from this repository:

```bash
mkdir -p ~/kp && cd ~/kp && repo init -u https://git.codelinaro.org/clo/la/kernelplatform/manifest.git -b release -m KERNEL.PLATFORM.5.0.r48-00400-kernel.0.xml --depth=1 && repo sync -c -j8 --no-tags --no-clone-bundle
```

```bash
cd ~/kp/kernel_platform && for x in bootable build build_with_bazel.py common-modules device.bazelrc external MODULE.bazel prebuilts system tools WORKSPACE WORKSPACE.bzlmod .source_date_epoch_dir; do mv $x ~/redwood-6.12-kernel/kernel_platform/ && echo kernel_platform/$x >> ~/redwood-6.12-kernel/.git/info/exclude; done
```

**4. Get your ROM's images.** The build and the zip reuse their ramdisks and
command line. Take them from a rooted phone running that ROM, or copy `boot.img`
and `vendor_boot.img` from the ROM's own files to `~/rom`:

```bash
mkdir -p ~/rom && adb shell 'su -c "for p in boot vendor_boot; do dd if=/dev/block/by-name/\$p\$(getprop ro.boot.slot_suffix) of=/sdcard/\$p.img; done"' && adb pull /sdcard/boot.img ~/rom/ && adb pull /sdcard/vendor_boot.img ~/rom/
```

```bash
bash ~/redwood-6.12/scripts/setup-work.sh ~/rom/boot.img ~/rom/vendor_boot.img
```

**5. Build the kernel, modules and `dtbo.img`:**

```bash
bash ~/work/build-all.sh
```

It stops at the first stage that fails and names it. To restart from that stage,
for example `stage2`:

```bash
FROM=stage2 bash ~/work/build-all.sh
```

The kernel is in
`~/redwood-6.12-kernel/kernel_platform/out/msm-kernel-lahaina-perf/dist/Image`
and the overlay image is `~/work/dtfast/dtbo.img`.

**6. Make what you want to flash.** For an AnyKernel3 zip, written to
`~/work/zip/Suvkernel-<version>-redwood-<date>.zip`:

```bash
bash ~/redwood-6.12/scripts/make-zip.sh ~/rom/boot.img ~/rom/vendor_boot.img
```

For plain images instead, written to `~/work/android/rom612/`:

```bash
bash ~/redwood-6.12/scripts/pack-rom612.sh ~/rom/boot.img ~/rom/vendor_boot.img
```

## Installing

- **Flashable zip.** `make-zip.sh` makes an AnyKernel3 zip that flashes from
  recovery. It replaces the kernel, `dtbo` and all of `vendor_boot`, and keeps
  the boot ramdisk, so KernelSU or Magisk stay installed. Its `vendor_boot` comes
  from the images you gave it, so flash it only on that same ROM build. Keep a
  backup of all three partitions first.
- **In a ROM.** Don't build the kernel inside the ROM. The ready-made
  kernel, modules and `dtbo.img` are in
  [device_xiaomi_redwood-kernel-6.12](https://github.com/suvojeet-sengupta/device_xiaomi_redwood-kernel-6.12),
  whose README lists the few lines a device tree needs. The redwood device
  tree's `clo-6.12` branch already uses it.

ROMs that build with Dolby set `debug.c2.use_dmabufheaps=1`; on this kernel
that leaves the 32-bit video codecs without their ION buffers, so set it
back to `0` in the device tree.

## Credits & Attribution

* **[Suvojeet Sengupta](https://github.com/suvojeet-sengupta)**: Original Redwood (POCO X5 Pro / SM7325) Linux 6.12 kernel platform bringup, 5.4-era vendor compatibility layer, WALT scheduler integration, and TrustZone ioctl bridges.
* **[ianchb](https://github.com/ianchb)**: Original Renoir Linux 5.15 device tree bringup, display clocks, and audio SLIMbus definitions.
* **[Failedmush](https://github.com/Failedmush1)**: Porting to Xiaomi Mi 11 Lite 5G (`renoir`, SM7350), Samsung K9 90Hz AMOLED display profiles, MicroSD CMD48 hardware bypass and continuous slot power hold, and BakaSU + SuSFS v2.4.0 integration.
* **Qualcomm & CodeLinaro**: For the kernel platform (`KERNEL.PLATFORM.5.0`).
* **Google**: For the Android Common Kernel (`android16-6.12`).
* **genie1997**: For Redwood 6.12 hardware fixes.
* **The LineageOS Project**: For charger drivers and sm8350 platform references.

Ported and maintained by Failedmush.
## License

The kernel is GPL-2.0, see `kernel_platform/common/COPYING`. Other parts
carry their own license headers.
