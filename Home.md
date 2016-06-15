# Introduction

# Linux setup

## Compile and install libnfc
    git clone https://github.com/nfc-tools/libnfc.git
    cd libnfc/
    git checkout tags/libnfc-1.7.1
    autoreconf -vis
    ./configure --with-drivers=pn532_uart --sysconfdir=/etc --prefix=/usr
    make
    sudo make install
    sudo mkdir /etc/nfc
    sudo mkdir /etc/nfc/devices.d
    sudo cp contrib/udev/42-pn53x.rules /etc/udev/rules.d/

The following files have to be created:

`/etc/nfc/libnfc.conf`

    # Allow device auto-detection (default: true)
    # Note: if this auto-detection is disabled, user has to set manually a device
    # configuration using file or environment variable
    allow_autoscan = true

`/etc/nfc/devices.d/pn532_via_uart2usb.conf`

    # Typical configuration file for PN532 board (ie. microbuilder.eu / Adafruit) device
    name = "Adafruit PN532 board via UART"
    connstring = pn532_uart:/dev/ttyUSB0
    allow_intrusive_scan = true
    log_level = 3