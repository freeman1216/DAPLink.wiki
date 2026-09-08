Build DAPlink for ST-Link V2/V2-1, keep STs bl and boot straight to the application if repluged

STs bootloader checks for a magic number in the last word of ROM and Daplink uses last kb of ROM for persistent settings, so this fork shrinks the firmware to allow a magic number to be patched in and persist

[This article has all the info](https://github.com/GMMan/st-link-hack/blob/master/paper/paper.md#main-function)

### Building
Setup the env:
```bash
cd DAPLink
pip install virtualenv
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
```

Compile version without MSD
```bash
tools/progen_compile.py stlink_if
```
Or with
```bash
tools/progen_compile.py stlink_msd_if
```
### Flashing
You need to use [this fork](https://codeberg.org/freeman1216/stlink-tool) of stlink-tool to patch in the magic number
Install then run
```bash
stlink-tool -m projectfiles/make_gcc_arm/stlink_if/build/stlink_if.bin
```
Or if using the version with MSD
```bash
stlink-tool -m projectfiles/make_gcc_arm/stlink_msd_if/build/stlink_msd_if.bin
```
### Usage
Since the device with this setup no longer boots to the bootloader first there are two options to enter it
1. Use the MSD version and create file ```start_bl.act``` in the root of DAPlinks virtual drive
2. Bump NRESET