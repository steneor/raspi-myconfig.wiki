# installation wiringpi

## Installation

You can either build it yourself or use the prebuilt binaries:

From source: create debian-package 

```
# fetch the source
sudo apt install git
git clone https://github.com/WiringPi/WiringPi.git
cd WiringPi

# build the package
./build debian
mv debian-template/wiringpi_3.14_arm64.deb .

# install it
sudo apt install ./wiringpi_3.14_arm64.deb
```

Prebuilt Binaries:Obtenez la dernière version [ici](https://github.com/WiringPi/WiringPi/releases).

```
Unzip/use the portable prebuilt verison:
#wget archive
wget https://github.com/WiringPi/WiringPi/releases/download/3.14/wiringpi_3.14_arm64.deb
# unzip the archive
#tar -xfv wiringpi_3.14_arm64.tar.gz

Install the debian package:

# install a dpkg
sudo apt install ./wiringpi_3.14_arm64.deb
```

## Test

```
gpio readall
```

## Configuration

## Ressources

 [https://github.com/WiringPi/WiringPi](https://github.com/WiringPi/WiringPi)
