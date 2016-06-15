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