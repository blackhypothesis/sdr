# SDR

## Fobos SDR
https://deepwiki.com/rigexpert

## Add Fobos SDR to the udev rules
On the host system add this file and reload the udev rules.
File: /etc/udev/rules.d/fobos-sdr.rules
```
#
# Fobos SDR project
# V.T.
# LGPL
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.
#

# original Fobos SDR
SUBSYSTEMS=="usb", ATTRS{idVendor}=="16d0", ATTRS{idProduct}=="132e", MODE="0660", GROUP="plugdev"
```
Then run
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## Run Docker Container
```bash
docker run --rm --privileged -it blackhypothesis/fedora-sdr-build:latest bash
```

## Check USB Devices
```
lsusb | grep Fobos
```
The Fobos SDR device should be listed.
```
Bus 002 Device 005: ID 16d0:132e MCS Fobos SDR
```

## Test Fobos SDR
```
cd /root/libfobos/build
./fobos_devinfo
```
This should give information about the Fobos SDR.
```
Fobos SDR get device info test app
API Info lib: 2.4.1 Jun 10 2026 06:01:34 drv: libusb
found devices: 1
  dev# 0  A1D610000363
    hw_revision:  3.0.0
    fw_version:   2.1.0 Jun 28 2024 14:58:12
    manufacturer: RigExpert
    product:      Fobos SDR
    serial:       A1D610000363
```

## Capture Some Events
```
./fobos_recorder
```
The File `rx.iq.wav` should be created in the same directory.

## Display The Content Of fx.iq.wav With rtl_433
```
rtl_433 -r CU8:rx.iq.wav
```

## SoapySDR
```
LD_LIBRARY_PATH=/usr/local/lib64 SoapySDRUtil --find

LD_LIBRARY_PATH=/usr/local/lib64 SoapySDRUtil --info
LD_LIBRARY_PATH=/usr/local/lib64 /root/SoapySDR/build/apps/SoapySDRUtil --info
```
Output:
```
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Lib Version: v0.8.1-g1551ea0d
API Version: v0.8.200
ABI Version: v0.8-3
Install root: /usr/local
Search path:  /usr/local/lib64/SoapySDR/modules0.8-3
Module found: /usr/local/lib64/SoapySDR/modules0.8-3/libFobosSDRSupport.so (1e2a33b)
Available factories... fobos
Available converters...
 -  CF32 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS16 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS32 -> [CS32]
 -   CS8 -> [CF32, CS16, CS8, CU16, CU8]
 -  CU16 -> [CF32, CS16, CS8]
 -   CU8 -> [CF32, CS16, CS8]
 -   F32 -> [F32, S16, S8, U16, U8]
 -   S16 -> [F32, S16, S8, U16, U8]
 -   S32 -> [S32]
 -    S8 -> [F32, S16, S8, U16, U8]
 -   U16 -> [F32, S16, S8]
 -    U8 -> [F32, S16, S8]
```

```
LD_LIBRARY_PATH=/usr/local/lib64 SoapySDRUtil --probe="driver=fobos"
```

## SDR++
```
dnf install glfw glfw-devel
dnf install fftw fftw-devel
dnf install volk volk-devel
dnf install libzstd libzstd-devel
```

Wasn't able to build it!

## gr-rigexpert https://github.com/rigexpert/gr-rigexpert.git

### mpir 
dnf install autoreconf aclocal
./autogen.sh

Wasn't able to build it!

## rx_sdr
dnf install gr-osmosdr (not sure if it is needed)


## SDRangel
```
dnf install sdrangel
```
https://koji.fedoraproject.org/koji/buildinfo?buildID=2930077


