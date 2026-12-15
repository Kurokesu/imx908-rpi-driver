# IMX908 kernel driver for Raspberry Pi

[![Build](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/build.yml/badge.svg)](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/build.yml)
[![Code style](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/code-style.yml/badge.svg)](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/code-style.yml)
[![Release](https://img.shields.io/github/v/release/Kurokesu/imx908-rpi-driver)](https://github.com/Kurokesu/imx908-rpi-driver/releases/latest)
[![Kurokesu apt archive](https://img.shields.io/badge/apt-Kurokesu_archive-D70A53?logo=debian)](https://apt.kurokesu.com)
[![Kernel 6.18+](https://img.shields.io/badge/kernel-6.18%2B-blue?logo=raspberrypi)](https://github.com/raspberrypi/linux/tree/rpi-6.18.y)

Raspberry Pi kernel driver for Sony IMX908, an 8.39 MP 1/2.8" CMOS sensor. Packages Sony's upstream driver as DKMS module until Raspberry Pi kernel carries it.

- 2-lane and 4-lane MIPI CSI-2
- 10-bit and 12-bit RAW output
- 3856×2176 @ 60 fps (10-bit)
- 3856×2176 @ 51 fps (12-bit)

![Kurokesu camera modules connected to a Raspberry Pi 5.](https://raw.githubusercontent.com/Kurokesu/imx908-rpi-driver/main/docs/kurokesu-on-pi.jpg)

## Install

Connect camera to CSI port with Pi powered off.

Update OS and reboot:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

> [!NOTE]
> Driver needs Raspberry Pi kernel 6.18 or newer. Check with `uname -r` after upgrade.

> [!IMPORTANT]
> If driver or camera stack was previously built from source, run one-time cleanup before first apt install. See [migrating from a source install](#migrating-from-a-source-install).

Enable Kurokesu apt archive (skip if already enabled):

```bash
curl -fsSLO https://apt.kurokesu.com/setup.sh
sudo sh setup.sh
```

Install driver and camera stack:

```bash
sudo apt update
sudo apt install -y imx908-rpi-dkms rpicam-apps
```

*With archive enabled, apt resolves Kurokesu `rpicam-apps` and `libcamera` forks with IMX908 support as updates to stock packages. Later updates arrive with regular `apt upgrade`.*

Edit boot configuration:

```bash
sudo nano /boot/firmware/config.txt
```

Make two changes:

1. Find `camera_auto_detect` near the top and set it to `0`:

   ```ini
   camera_auto_detect=0
   ```

2. Add `dtoverlay=imx908` under the `[all]` section at the bottom of the file:

   ```ini
   [all]
   dtoverlay=imx908
   ```

*If camera is connected to cam0 port, use `dtoverlay=imx908,cam0` instead. See [cam0](#cam0).*

Save and exit.

`config.txt` changes take effect after reboot:

```bash
sudo reboot
```

Verify camera is detected:

```bash
rpicam-hello --list-cameras
```

Start live preview:

```bash
rpicam-hello -t 0
```

On headless systems, capture a still image instead:

```bash
rpicam-still -o test.jpg
```

## dtoverlay options

`imx908` overlay supports comma-separated options to override defaults:

| option | description | default |
| --- | --- | --- |
| [`cam0`](#cam0) | Use cam0 port instead of cam1 | cam1 |
| [`4lane`](#4lane) | Use 4-lane MIPI CSI-2 (if wired) | 2 lanes |
| [`link-frequency=<Hz>`](#link-frequency) | Set MIPI CSI-2 link frequency (Hz) | 720000000 |
| `rotation=<deg>` | Sensor mounting rotation | 0 |
| `orientation=<n>` | Camera orientation (0 front, 1 back, 2 external) | 2 |

### cam0

If camera is connected to cam0 port, append `,cam0`:

```ini
dtoverlay=imx908,cam0
```

### 4lane

To enable 4-lane MIPI CSI-2, append `,4lane`:

```ini
dtoverlay=imx908,4lane
```

> [!WARNING]
> Before using `4lane`, confirm your camera port actually supports 4-lane MIPI CSI. Not all Raspberry Pi models and carrier boards provide 4-lane MIPI CSI on both ports.

### link-frequency

Supported link frequencies:

| Link frequency | Option value |
| --- | --- |
| 720 MHz (default) | `720000000` |
| 594 MHz | `594000000` |
| 445.5 MHz | `445500000` |
| 360 MHz | `360000000` |
| 297 MHz | `297000000` |

To set link frequency to 594 MHz, append `,link-frequency=594000000`:

```ini
dtoverlay=imx908,link-frequency=594000000
```

> [!NOTE]
> Driver also accepts 891, 1039.5 and 1188 MHz, but these exceed Raspberry Pi 5 limit of 1500 Mbps/lane.

#### Output formats

| Link frequency | Data rate / lane | Lanes | Bit depth | Width | Height | Max FPS |
| --- | --- | --- | --- | --- | --- | --- |
| **3856×2176 (full resolution)** | | | | | | |
| 297 MHz | 594 Mbps | 2 | 10 | 3856 | 2176 | 13.4 fps |
| 297 MHz | 594 Mbps | 2 | 12 | 3856 | 2176 | 11.2 fps |
| 360 MHz | 720 Mbps | 2 | 10 | 3856 | 2176 | 16.2 fps |
| 360 MHz | 720 Mbps | 2 | 12 | 3856 | 2176 | 13.6 fps |
| 445.5 MHz | 891 Mbps | 2 | 10 | 3856 | 2176 | 20.0 fps |
| 445.5 MHz | 891 Mbps | 2 | 12 | 3856 | 2176 | 16.7 fps |
| 594 MHz | 1188 Mbps | 2 | 10 | 3856 | 2176 | 26.4 fps |
| 594 MHz | 1188 Mbps | 2 | 12 | 3856 | 2176 | 22.1 fps |
| 720 MHz | 1440 Mbps | 2 | 10 | 3856 | 2176 | 31.7 fps |
| 720 MHz | 1440 Mbps | 2 | 12 | 3856 | 2176 | 26.6 fps |
| 297 MHz | 594 Mbps | 4 | 10 | 3856 | 2176 | 26.4 fps |
| 297 MHz | 594 Mbps | 4 | 12 | 3856 | 2176 | 22.1 fps |
| 360 MHz | 720 Mbps | 4 | 10 | 3856 | 2176 | 31.7 fps |
| 360 MHz | 720 Mbps | 4 | 12 | 3856 | 2176 | 26.6 fps |
| 445.5 MHz | 891 Mbps | 4 | 10 | 3856 | 2176 | 38.8 fps |
| 445.5 MHz | 891 Mbps | 4 | 12 | 3856 | 2176 | 32.7 fps |
| 594 MHz | 1188 Mbps | 4 | 10 | 3856 | 2176 | 50.8 fps* |
| 594 MHz | 1188 Mbps | 4 | 12 | 3856 | 2176 | 42.9 fps |
| 720 MHz | 1440 Mbps | 4 | 10 | 3856 | 2176 | 60.5 fps* |
| 720 MHz | 1440 Mbps | 4 | 12 | 3856 | 2176 | 51.3 fps* |

*\* 45.0 fps on Pi 5, which processes up to 390 Mpix/s.*

> [!TIP]
> Options can be combined. Example (cam0, 4-lane, 594 MHz):
>
> ```ini
> dtoverlay=imx908,cam0,4lane,link-frequency=594000000
> ```

## Build from source

Install required tools:

```bash
sudo apt install -y git
sudo apt install -y --no-install-recommends dkms
```

Clone this repository:

```bash
cd ~
git clone https://github.com/Kurokesu/imx908-rpi-driver.git
cd imx908-rpi-driver/
```

If driver was installed from apt archive previously, remove it first:

```bash
sudo apt remove imx908-rpi-dkms
```

Run install script:

```bash
sudo ./install.sh
```

Camera stack, boot configuration and verification follow [Install](#install). Skip `imx908-rpi-dkms` there, only `rpicam-apps` is needed. To build `libcamera` and `rpicam-apps` from source as well, see [libcamera/BUILDING.md](https://github.com/Kurokesu/libcamera/blob/kurokesu/BUILDING.md).

Run uninstall script to remove driver:

```bash
sudo ./uninstall.sh
```

*`uninstall.sh` removes every `imx908` version installed from source.*

Remove `dtoverlay=imx908` from `/boot/firmware/config.txt`, then reboot.

## Migrating from a source install

One-time cleanup before first apt install.

Remove `imx908` driver installed from source:

```bash
cd ~/imx908-rpi-driver
git pull
sudo ./uninstall.sh
```

Source-built `libcamera` and `rpicam-apps` install to `/usr/local` and shadow packaged binaries. Remove them:

> [!WARNING]
> Command below deletes everything under `/usr/local` with `libcamera`, `rpicam` or `libpisp` in its name, including custom scripts or files named after them.

```bash
sudo find /usr/local -depth \( -name '*libcamera*' -o -name '*rpicam*' -o -name '*libpisp*' \) -exec rm -rf {} +
```

Cleanup complete. Continue with [install steps](#install).

## Driver source

`imx908.c` is based on Sony's driver from linux-media `next`, commit [4c636c93](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/4c636c93) "media: i2c: Add Sony IMX908 image sensor driver". Changes on top:

- Drop client info argument from subdev pad operations, since Raspberry Pi kernel 6.18 does not have it yet
- Add line overhead to minimum line length, so frames stay intact at minimum horizontal blanking
- Lock flips while streaming
- Match readout window to reported crop
- Add crop selection

## Credits

- Lachlan Michael (Sony Semiconductor Solutions) for [driver](https://gitlab.freedesktop.org/linux-media/media-committers/-/blob/next/drivers/media/i2c/imx908.c)
