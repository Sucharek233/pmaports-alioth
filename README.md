# pmaports-alioth — kernel 6.15.1 branch

**Kernel version:** 6.15.1 (`linux-postmarketos-qcom-sm8250-alioth` pkgver)

**Credits:** The `device-xiaomi-alioth`, `firmware-xiaomi-alioth` and `linux-postmarketos-qcom-sm8250-alioth` packages on this branch come from [Ayushskull7/pmaports-alioth-new](https://github.com/Ayushskull7/pmaports-alioth-new) at commit [`cad27bda19f58b5e626a505988a1449b824cfc69`](https://github.com/Ayushskull7/pmaports-alioth-new/commit/cad27bda19f58b5e626a505988a1449b824cfc69) — see the import commit on this branch for details.

> **How to tell contributions apart:** everything in this banner, and everything outside the "Original README" section below, is the part added/maintained by [Sucharek233](https://github.com/Sucharek233) in `pmaports-alioth`. The text under "Original README" is reproduced unchanged from the original Ayushskull7/pmaports-alioth-new README.

## Original README:

**pmaport for xiaomi poco f3 - alioth**

**Table of Contents**
- [1. Installation guide](#1-installation-guide)
- [2. Current State](#2-current-state)
- [3. Introduction](#3-introduction)
- [4. Getting the Kernel to Work](#4-getting-the-kernel-to-work)
  - [4.1. Key Config Changes from nikroks defconfig:](#41-key-config-changes-from-nikroks-defconfig)
- [5. Getting UART Logs](#5-getting-uart-logs)
  - [5.1. Kernel UART Configuration](#51-kernel-uart-configuration)
  - [5.2. Finding UART Pins on the Phone's PCB](#52-finding-uart-pins-on-the-phones-pcb)
  - [5.3. UART to USB-A Converter with Level Shifter from NPN Transistors](#53-uart-to-usb-a-converter-with-level-shifter-from-npn-transistors)
  - [5.4. Arduino Code](#54-arduino-code)
  - [5.5. Capturing the Logs](#55-capturing-the-logs)

---
# 1. Installation guide

After building the device with systemd:
```
fastboot erase dtbo_b
pmbootstrap flasher flash_rootfs --partition userdata
pmbootstrap flasher flash_kernel --partition boot_b
fastboot set_active b
fastboot reboot
```

~~Needs reboot after first boot, because of the issues with GUI.~~

# 2. Current State
Device was built and tested with plasma-mobile UI with systemd.

If **building kernel crashes** because of the RAM usage disable `Link Time
Optimization` in the defconfig. 

It works without major issues, most importantly WiFi with `nmtui` is available.

Little cranky at times, TODO:
 - Improve camera and speakers quality 
 - Move to generic sm8250-linux instead of nikroks

Done:
 - ~~Enable bluetooth - disabled to enable UART debugging~~
 - ~~Changed NetworkManagers powersave option - changed powersave to 2 in NetworkManager for better responsivness~~
 - ~~Fix why **the phones needs to be rebooted after flashing** because GUI doesnt want to start~~
 - ~~Verify which defconfig options are needed~~

# 3. Introduction
This phone uses qcom sm8250 CPU and adreno650 GPU, so the port was based on existing postmarketOS work for this chip. Good starting point: [Xiaomi Mi Pad 5 Pro (xiaomi-elish)](https://wiki.postmarketos.org/wiki/Xiaomi_Mi_Pad_5_Pro_(xiaomi-elish))

I also found this [alioth pmaport by nikroks](https://github.com/mainlining/pmaports/tree/nikroks/alioth), but for some reason it crashes straight back to fastboot.

Good guy @Maledict found that defconfig from Mi Pad 5 Pro worked with [linux fork by nikroks](https://github.com/mainlining/linux/tree/nikroks/alioth).

We can call this our starting point.

# 4. Getting the Kernel to Work

The nikroks kernel had potential but needed some config tweaking. Started with the basic setup:
```bash
source envkernel.sh
make defconfig sm8250.config
```
 All changes were made with `make menuconfig`.

The first thing I checked was the CPU architecture of the Poco F3: it uses **Cortex A77** and **Cortex A55** cores. According to the [ARM manual](https://developer.arm.com/documentation/101111/0101/AArch64-System-registers/ID-AA64MMFR2-EL1--AArch64-Memory-Model-Feature-Register-2--EL1?lang=en) these cores support 48 bit virtual addresses and do not implement LVA (Large Virtual Addressing). The relevant ID register field:

```
 VARange, [19:16]

    Indicates support for a larger virtual address. The value is:

    0x0
        VMSAv8-64 supports 48-bit virtual addresses. 
```

Based on this, I changed the kernel configuration to match the hardware capabilities:
- `CONFIG_ARM64_VA_BITS` to 48
- `CONFIG_PGTABLE_LEVELS` to 4


MMC doesn't seem needed since we only have UFS memory, so disabled `CONFIG_MMC`. Same deal with `CONFIG_ATA`.

Phone has GPU so DRM should work - adreno650 support is there.

## 4.1. Key Config Changes from nikroks defconfig:
```
changed preempt to none

CONFIG_DM_INTEGRITY to y
CONFIG_USB_MASS_STORAGE to n
CONFIG_ANDROID_BINDERFS to n
CONFIG_ZRAM_BACKEND_ZSTD to y

!!!! CONFIG_EFI_ZBOOT to n !!!! <-- THE IMPOSTOR
```

*The breakthrough:* After changing `CONFIG_EFI_ZBOOT` to `n`, it started working! Since the phone is missing EFI, this part was never being decompressed - and that was the biggest issue with the config. UART logs showing missing DTB pointed at the decompression issue and further confirms that the phone doesn't have EFI.

# 5. Getting UART Logs

UART logs were configured before the elish defconfig was discovered as working. Because the nikroks defconfig failed pretty early, the only logs visible in early work were **Android BootLoader (ABL) logs**, which is still cool. 

 - Dumps can be found [here](Notes/uart_logs).

## 5.1. Kernel UART Configuration
**Device Tree:** The kernel DTB must be patched to designate the appropriate UART interface as serial0 output, as demonstrated in [this patch](linux-postmarketos-qcom-sm8250-alioth/0001-modified-dts-to-see-kernel-data-on-uart.patch).

**Kernel Command Line:** The following parameters enable comprehensive UART logging: \
`deviceinfo_kernel_cmdline="console=ttyMSM0,115200n8 earlycon earlyprintk loglevel=15 console=tty0"`

Where:
 - `console=ttyMSM0,115200n8` - Primary UART console at 115200 baud. MSM is qcom specific
 - `earlycon` - Enable early console during boot initialization
 - `earlyprintk` - Enable early kernel printk messages
 - `loglevel=15` - Maximum kernel log verbosity (debug level)
 - `console=tty0` - Mirror output to virtual terminal (phone's screen)

## 5.2. Finding UART Pins on the Phone's PCB

[pmOS wiki for xiaomi poco F3](https://wiki.postmarketos.org/wiki/Xiaomi_POCO_F3_(xiaomi-alioth)) already contains info about UART TX location.

To verify it I looked for the phone schematic on yandex and [found it here](https://vk.com/wall-203976641_3526) (but it can contain viruses, use at your own risk).

| ![UART schema](images/uart_pins_schema.png) | ![UART TX PCB](images/uart_tx_pcb.png) |
| ------------------------------------------- | -------------------------------------- |
| _UART pins described on phone's schema_      | _UART TX location on the PCB_          |

We don't really need RX for reading logs. Also according to the PCB schema, RX pin (TP7307) is located on the other side of the PCB which would require disassembling the whole board.

So I decided to solder a wire to the UART TX pin only, and for ground I connected GND to the phone’s metal chassis, which is tied to the board's ground. Example image from pmOS wiki:
| ![UART TX on alioth PCB](images/Alioth_uart.jpg) |
| ------------------------------------------------ |
| _UART TX marked on the poco F3 PCB_              |

## 5.3. UART to USB-A Converter with Level Shifter from NPN Transistors

I didn't have a UART to USB-A converter so I had to get creative. Found an _Arduino UNO R3_ which by default communicates with the computer via UART protocol on pins 0 and 1.

**Be careful:** if anything is plugged into pins 0 or 1, flashing can fail. Keep this in mind when uploading code.

**The voltage problem:** After checking with multimeter, the phone's UART works on **1.8V** while Arduino's logic works on **5V** (possibly could work with 3.3V). So I had to design a level shifter from what was available.

In my Arduino kit I found a few [NPN transistors BC547B](https://www.farnell.com/datasheets/410427.pdf) - their specs were fast enough for 115200 bit/s, so I used them to create this level shifter:

| ![level shifter schema](images/level_shifter-schema.png)       |
| -------------------------------------------------------------- |
| _Level shifter with transistors as if connected to the device_ |

**Don't forget to connect phone's ground to Arduino's ground, for the same reference point.**

Final working connection:
| ![level shifter photo](images/uart_connection_photo.jpeg) |
| --------------------------------------------------------- |
| _Phone connected to the arduino via level shifter_        |

## 5.4. Arduino Code

Simple passthrough from RX to TX:
```cpp
String receivedMessage;

void setup() {
  Serial.begin(115200);
  Serial.print("UART adapter begin:\r\n");
}

void loop() {
  while (Serial.available() > 0) {
    char receivedChar = Serial.read();

    if (receivedChar == '\n') {
      Serial.println(receivedMessage);  // Print the received message in the Serial monitor
      receivedMessage = "";  // Reset the received message
    } 
    else {
      receivedMessage += receivedChar;  // Append characters to the received message
    }
  }
}
```

## 5.5. Capturing the Logs

Connect arduino to the computer and listen via `minicom`, logs will be saved to uart_logs.txt file:
```bash
minicom -b 115200 -D /dev/ttyACM0 -C uart_logs.txt
```

---

# Mainline Linux on Xiaomi Poco F3 (alioth)

Mainline Linux kernel, postmarketOS packages, and Fedora ARM64 (KDE Plasma Mobile) integration for the **Xiaomi Poco F3 / Redmi K40** (codename: `alioth`), powered by Qualcomm Snapdragon 870 / 865 (SM8250).

---

## What Works / What Doesn't Work

### ✅ What Works
* **Display**: 6.67" AMOLED Samsung AMS667XX01 (1080x2400 @ 120Hz refresh rate)
* **Touchscreen**: FocalTech FT8756 with multi-touch support
* **GPU Acceleration**: Adreno 650 3D hardware acceleration via Mesa Freedreno and Turnip Vulkan
* **Audio**: Stereo sound via dual Cirrus Logic CS35L41 amplifiers with calibrated ALSA UCM2 profiles
* **Wi-Fi 6**: Qualcomm QCA6390 (ath11k via PCIe)
* **Bluetooth**: Bluetooth 5.1 via `hci_qca` UART
* **Cellular Data (5G / 4G)**: Qualcomm Snapdragon X55 (SDX55 flashless modem via PCIe MHI, QRTR, and RmNet; partial, see [Known Bugs](#known-bugs--limitations))
* **Dual SIM**: Carrier registration and slot selection via Plasma Mobile UI and `alioth-switch-sim`
* **Sensors**: Accelerometer, gyroscope, light, and proximity sensors via `libssc`
* **Battery & Power**: Accurate battery percentage, charging status, and thermal sensors
* **USB**: USB Type-C OTG and USB gadget networking

### 🟡 Work in Progress / What Doesn't Work
* **Camera**: Sensors and ISP (CamX / CAMSS) work in progress
* **VoLTE / In-Call Voice Audio**: Audio routing for cellular voice calls in development
* **Mobile Data (Single SIM)**: Mobile data only works when both SIM slots are populated (see [Bugs](#known-bugs--limitations))
* **Modem Wake from Sleep**: Cellular modem does not recover after system suspend `s2idle` (see [Bugs](#known-bugs--limitations))

---

## Known Bugs & Limitations

* **Mobile Data Partial (Requires Both SIM Slots Filled)**:
  Mobile data currently only works if both physical SIM card slots are populated. If only a single SIM card is inserted, mobile data fails to establish a connection.

* **Cellular Disconnect after Sleep (`s2idle`)**:
  When the device wakes up from system suspend, the SDX55 modem PCIe link desynchronizes (`mhi0: Did not enter M0 state`), dropping cellular data until reboot. Suspend is kept enabled by default to preserve battery life.
  👉 See **[Notes/008-modem-suspend-sleep-bug.md](Notes/008-modem-suspend-sleep-bug.md)** for detailed technical analysis and optional workarounds.

* **No EFI / ZBOOT Support**:
  Alioth bootloader cannot decompress ZBOOT kernels; `CONFIG_EFI_ZBOOT` must remain disabled (`=n`).

* **Audio Amp Buzz without UCM2 Profile**:
  Uncalibrated CS35L41 amplifiers produce a hardware buzzing noise if UCM2 profiles or ALSA volume controls are uninitialized. See **[Notes/001-debuggin_buzz.md](Notes/001-debuggin_buzz.md)**.

---

## Releases & Prebuilt Images

Prebuilt images and download links:
* [**`boot_fedora.img`**](https://drive.google.com/file/d/1o0CHJ_t2dDaJBsw4z18Q8LJnaVj3Tcyg/view?usp=sharing): Boot image for single boot Fedora on the `userdata` partition.
* [**`boot_linux.img`**](https://drive.google.com/file/d/1fjLjzjRp42_BfnwK15h1JfelPD1H3jbA/view?usp=sharing): Boot image for dual boot Fedora on the dedicated `linux` partition.
* [**`fedora-rootfs.simg`**](https://drive.google.com/file/d/1sO2Ap_LXBtzJUo7GjTCbCY0Mi19DqjCf/view?usp=sharing): Prebuilt Fedora KDE Mobile rootfs sparse image with injected kernel modules, firmware, UCM2 audio profiles, cellular services, and `qbootctl`.
* [**`BootControl` APK**](https://github.com/capntrips/BootControl/releases/download/v1.0.0-alpha03/BootControl-v1.0.0-alpha03.apk): Android application to switch A/B slots directly from Android.

Also available on **[GitHub Releases](https://github.com/rusyd4/pmaports-alioth/releases)**.

---

## Documentation

Comprehensive guides are organized in the [`docs/`](docs/) directory:

### 📖 User Guides
* **[Installation Guide](docs/user/installation.md)**: Flashing postmarketOS and standalone Fedora ARM64.
* **[Dual Boot Guide (Android + Fedora)](docs/user/dualboot.md)**: Repartitioning UFS storage to run Android alongside Fedora Linux.
* **[Daily Configuration & Usage](docs/user/configuration.md)**: Audio calibration, dual-SIM switching, SSH setup, and updating safely.

### 🛠️ Developer Guides
* **[Kernel Architecture & defconfig](docs/dev/kernel.md)**: SM8250 kernel tree, defconfig options, and module building.
* **[SDX55 5G Modem Bring-Up](docs/dev/modem-bringup.md)**: MHI architecture, Sahara firmware loading, and QRTR/EFS daemons.
* **[Wi-Fi & Bluetooth Bring-Up](docs/dev/wifi-bluetooth.md)**: QCA6390 MHI power state transitions and Bluetooth UART.
* **[Device Tree & Audio Subsystem](docs/dev/dts-and-audio.md)**: DTS structure, amplifier calibration, and UCM2 profiles.
* **[Hardware UART Debugging](docs/dev/uart-debugging.md)**: Test points, 1.8V level shifters, and serial boot logs.
* **[Fedora Rootfs Automation](docs/dev/fedora-rootfs.md)**: Architecture of `prepare-fedora-rootfs.sh` and sparse image generator.
* **[Notes Directory](Notes/)**: Raw research logs, register dumps, and bring-up history.

---

## Tools Included

* **[`tools/parted/`](tools/parted/)**: Standalone ARM64 GNU Parted bundle (includes musl loader and libraries) for recovery environments (TWRP / OrangeFox).
* **[`tools/qbootctl`](tools/qbootctl)**: Statically linked ARM64 binary to query and toggle A/B boot slots directly from Linux userspace.

---

## Credits & Acknowledgments

* **Vitalii Skorkin ([@nikroks](https://github.com/N1kroks))**: Initial mainline Alioth port, Samsung AMS667XX01 panel driver, and FT8756 touchscreen driver.
* **Bartek G ([@bartek-g](https://github.com/bartek-g))**: pmaports packaging, generic SM8250 kernel migration, DTS maintenance, and audio fixes.
* **[@cancelledbit](https://github.com/cancelledbit)**: Reverse engineering and complete bring-up of the SDX55 modem on mainline Linux ([`alioth-modem`](https://github.com/cancelledbit/alioth-modem)).
* **postmarketOS Community & SM8250 Mainlining Team**: Upstream Linux kernel support for the Snapdragon 865/870 platform.
* **[linux-msm](https://github.com/linux-msm)**: Authors of `qbootctl` and Qualcomm mainline tooling.
* **Freedreno Community**: Open-source Mesa Adreno GPU drivers and Turnip Vulkan.
