# SIGpi

## Introduction

SIGpi is a "go-kit" for Signal Intelligence (SIGINT) enthusiasts with emphasis on capabilities in the VHF, UHF, and SHF spectrum. For completeness, HF spectrum related software is included for optional install. This (bash) shell script builds SIGINT tools on a **Raspberry Pi4 4GB RAM**  with 32GB microSD card running **Raspberry Pi OS Full (64-bit)**. The script MUST be run as user **pi**.

## Requirements

- [Raspberry Pi 4 4GB Model B ](https://www.amazon.com/CanaKit-Raspberry-4GB-Starter-Kit/dp/B07V5JTMV9) minimum
- [32GB microSDHC card Class 10](https://www.amazon.com/gp/product/B06XWN9Q99)
- [Raspberry Pi OS Full "Bullseye" 32 bit](https://www.raspberrypi.com/software/) or [64 Bit](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2021-11-08/)

### How about other architectures?
The last build focused on Ubuntu 20.04 LTS on x86_64 can be found on the [SIGbox repo](https://github.com/joecupano/SIGbox)

## Quick Install

- Login as Pi on your **fresh install of Raspberry Pi OS Full**
- Create a directory in your home directory called SIG and switch into it
- Clone the SIGpi repo
- Run **SIGpi_installer.sh**
- Follow script instructions.

```
sudo apt-get install -y build-essential cmake git
mkdir ~/SIG && cd ~/SIG
git clone https://github.com/joecupano/SIGpi.git
cd SIGpi
./SIGpi_installer.sh
```

## Features

### Current or -1 Releases
We make best effort to include the most recent releases of popular packages and include tools to update your install

### Installs and Updates
Perhaps you forgot to add an application during your initial run of SIGpi_installer or there is a new software release available of SDRangel. SIGpi includes its own package management tool for software it supports using similar syntax distro package managers like APT (install, remove, purge, update, upgrade.)

Example
```
SIGpi install gqrx
```

### Multi-Architecture
Though our first priority of support platforms is the **Raspberry Pi4 4GB RAM** running **Raspberry Pi OS Full (64-bit)**, this build will install and run on the following:

- Raspberry Pi4 4GB RAM running Raspberry Pi OS Full (32-bit)
- Ubuntu 20.04 LTS (x86, x86_64, aarch64)

### Amateur Radio is nice but we are SIGINT FOCUSED

While tools are included for Amateur Radio, it is not this builds focus. We are focused on the ability to detect and decipher the range of RF signals around us from consumer IoT to critical infrastructure for educational purposes and provide tools to assist those with spectrum planning responsibiity to better visualize spectrum utilization around them.

## What Else
Yes, I know there are more apps installed. There is no short-cut and must defer you to the documentation on their respective sites

