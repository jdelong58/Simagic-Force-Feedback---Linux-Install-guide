# Simagic Alpha Mini Force Feedback on SteamOS — Setup Guide

## 1. Verify the wheel is detected

Connect the Simagic wheel base, then check:

```bash
sudo dmesg | grep -i simagic
```

Expected:

```
Product: SIMAGIC Alpha Mini
Manufacturer: SIMAGIC
```

Check input devices:

```bash
grep -i simagic /proc/bus/input/devices
```

Expected:

```
N: Name="SIMAGIC SIMAGIC Alpha Mini"
```

At this point Linux sees the wheel, but FFB will not work yet.

## 2. Enable writable SteamOS system

SteamOS normally protects the filesystem. Check:

```bash
sudo steamos-readonly status
```

If it says `enabled`, disable it:

```bash
sudo steamos-readonly disable
```

Verify:

```bash
sudo steamos-readonly status
```

Expected: `disabled`

## 3. Install build tools

```bash
sudo pacman -S --needed base-devel git
```

## 4. Install matching kernel headers

This is the important SteamOS-specific step. Check your kernel:

```bash
uname -r
```

Example:

```
6.16.12-valve24.5-1-neptune-616-gb2f7cfe85e45
```

Find matching headers:

```bash
pacman -Ss linux-neptune | grep headers
```

For the example above:

```bash
sudo pacman -S linux-neptune-616-headers
```

Confirm:

```bash
ls -la /usr/lib/modules/$(uname -r)/build
```

You should see the kernel source tree.

## 5. Download the Simagic FFB driver

```bash
cd ~
git clone https://github.com/JacKeTUs/simagic-ff.git
cd ~/simagic-ff
```

## 6. Build the kernel module

```bash
make
```

Successful output:

```
CC [M] hid-simagic.o
CC [M] hid-simagic-settings.o
CC [M] hid-simagic-sysfs.o
LD [M] hid-simagic-ff.o
BTF [M] hid-simagic-ff.ko
```

Confirm:

```bash
ls -lh *.ko
```

Expected: `hid-simagic-ff.ko`

## 7. Test-load the driver

```bash
sudo insmod hid-simagic-ff.ko
lsmod | grep simagic
```

Expected: `hid_simagic_ff`

Check kernel messages:

```bash
sudo dmesg | tail -50
```

Success looks like:

```
simagic-ff 0003:0483:0522:
input inputXX: Force feedback for Simagic wheel
```

## 8. Verify Linux sees FFB

Install evtest:

```bash
sudo pacman -S evtest
sudo evtest
```

Select: `SIMAGIC SIMAGIC Alpha Mini`

You should see:

```
Event type 21 (EV_FF)

FF_RUMBLE
FF_PERIODIC
FF_CONSTANT
FF_SPRING
FF_FRICTION
FF_DAMPER
FF_INERTIA
FF_GAIN
```

This confirms Linux has full force-feedback capability.

## 9. Install DKMS so it survives reboots

```bash
sudo pacman -S dkms
sudo cp -r ~/simagic-ff /usr/src/simagic-ff-1.0
```

The driver already contains `dkms.conf`. Then:

```bash
sudo dkms add simagic-ff/1.0
sudo dkms build simagic-ff/1.0
sudo dkms install simagic-ff/1.0
dkms status
```

Expected: `simagic-ff/1.0 installed`

## 10. Reboot and verify persistence

```bash
reboot
```

After reboot:

```bash
lsmod | grep simagic
```

Expected: `hid_simagic_ff`

Then:

```bash
sudo dmesg | grep -i simagic
```

Expected:

```
input inputXX: Force feedback for Simagic wheel
```

## 11. Configure Steam games

For racing games, in Steam:

**Game → Properties → Controller → Disable Steam Input**

Do this for:

- Assetto Corsa
- Assetto Corsa Competizione
- Automobilista 2
- BeamNG.drive
- Dirt Rally
- iRacing (if using Linux client)

The game should see `SIMAGIC SIMAGIC Alpha Mini`, **not** `Steam Virtual Controller`.

## Troubleshooting

### Wheel detected but no FFB

```bash
lsmod | grep simagic
```

If empty:

```bash
sudo modprobe hid_simagic_ff
```

### Missing kernel headers

If `/usr/lib/modules/$(uname -r)/build` does not exist, install matching headers:

```bash
pacman -Ss linux-neptune | grep headers
```

The header version must match your running kernel.

### "Invalid code 768 type 1" messages

Example:

```
SIMAGIC Alpha Mini: Invalid code 768 type 1
```

**Ignore them.** They are caused by Simagic proprietary HID button codes and do not affect FFB.

## Credits

Force feedback driver by [JacKeTUs](https://github.com/JacKeTUs) —
[simagic-ff](https://github.com/JacKeTUs/simagic-ff) (GPL-2.0).
All driver code, including [hid-simagic.c](https://github.com/JacKeTUs/simagic-ff/blob/master/hid-simagic.c),
is their work. This guide only covers installation on SteamOS.
