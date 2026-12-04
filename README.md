# IMX908 kernel driver for Raspberry Pi

[![Build](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/build.yml/badge.svg)](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/build.yml)
[![Code style](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/code-style.yml/badge.svg)](https://github.com/Kurokesu/imx908-rpi-driver/actions/workflows/code-style.yml)
[![Release](https://img.shields.io/github/v/release/Kurokesu/imx908-rpi-driver)](https://github.com/Kurokesu/imx908-rpi-driver/releases/latest)
[![Kurokesu apt archive](https://img.shields.io/badge/apt-Kurokesu_archive-D70A53?logo=debian)](https://apt.kurokesu.com)
[![Kernel 6.18+](https://img.shields.io/badge/kernel-6.18%2B-blue?logo=raspberrypi)](https://github.com/raspberrypi/linux/tree/rpi-6.18.y)

Raspberry Pi kernel driver for Sony IMX908, an 8.39 MP 1/2.8" CMOS sensor. Packages Sony's upstream driver as DKMS module until Raspberry Pi kernel carries it.

- 2-lane and 4-lane MIPI CSI-2
- 10-bit and 12-bit RAW output
- 3856×2176 (full resolution)

![Kurokesu camera modules connected to a Raspberry Pi 5.](https://raw.githubusercontent.com/Kurokesu/imx908-rpi-driver/main/docs/kurokesu-on-pi.jpg)

> [!IMPORTANT]
> Early bring-up, not yet validated on hardware.

## Install

Connect camera to CSI port with Pi powered off.

Update OS and reboot:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

> [!NOTE]
> Driver needs Raspberry Pi kernel 6.18 or newer. Check with `uname -r` after upgrade.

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
| `rotation=<deg>` | Sensor mounting rotation | 180 |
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

Default link frequency is 720 MHz (1440 Mbps/lane). Driver also accepts 297, 360, 445.5, 594, 891, 1039.5 and 1188 MHz.

To change link frequency, append `,link-frequency=<Hz>`:

```ini
dtoverlay=imx908,link-frequency=594000000
```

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

## Driver source

`imx908.c` is Sony's driver from linux-media `next`, commit [4c636c93](https://gitlab.freedesktop.org/linux-media/media-committers/-/commit/4c636c93) "media: i2c: Add Sony IMX908 image sensor driver". Only change drops client info argument from subdev pad operations, since Raspberry Pi kernel 6.18 does not have it yet. Driver fixes go upstream to linux-media.

## Credits

- Lachlan Michael (Sony Semiconductor Solutions) for [driver](https://gitlab.freedesktop.org/linux-media/media-committers/-/blob/next/drivers/media/i2c/imx908.c)
