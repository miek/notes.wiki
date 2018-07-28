* Install `gcc-arm-embedded`. I'm using v7.3.1 from this PPA: https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa
* Install `nrfutil` with `pip install nrfutil`.
* Get the SDK v15 from https://developer.nordicsemi.com/nRF5_SDK/nRF5_SDK_v15.x.x/ and extract it somewhere.
* Edit `<SDK_PATH>/components/toolchain/gcc/Makefile.posix` with your path/version. Mine looks like this:
```
GNU_INSTALL_ROOT ?= /usr/bin/
GNU_VERSION ?= 7.3.1
GNU_PREFIX ?= arm-none-eabi
```
* Build a package with the softdevice and flash it:

```
nrfutil pkg generate --softdevice components/softdevice/s140/hex/s140_nrf52_6.0.0_softdevice.hex --hw-version 52 --sd-req 0 s140.zip
nrfutil dfu usb_serial -pkg s140.zip -p /dev/ttyACM0
```
If nrfutil complains about unexpected OP_CODES, try again. It seems to be intermittent. Also, make sure the dongle is in bootloader mode with the slow flashing red light.

* Build an example that supports `pca10059` (the dongle):

```
$ cd examples/ble_peripheral/ble_app_blinky/pca10059/s140/armgcc/
$ make
```

* Build a package and flash it:

```
nrfutil pkg generate --application _build/nrf52840_xxaa.hex --hw-version 52 --sd-req 0xa9 --debug-mode pkg.zip
nrfutil dfu usb_serial -pkg pkg.zip -p /dev/ttyACM0
```

* If all went well, it should come up on BLE as 'NORDIC_BLINKY'. Use nRF connect on a phone to mess with it.