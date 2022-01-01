# SIGpi

## Introduction

SIGpi is a "go-kit" for Signal Intelligence (SIGINT) enthusiasts with emphasis on capabilities in the VHF, UHF, and SHF spectrum. For completeness, HF spectrum related software is included for optional install. This (bash) shell script builds SIGINT tools on a **Raspberry Pi4 4GB RAM**  with 32GB microSD card running **Raspberry Pi OS Full (64-bit)**. The script MUST be run as user **pi**.

## Requirements

- [Raspberry Pi 4 4GB Model B ](https://www.amazon.com/CanaKit-Raspberry-4GB-Starter-Kit/dp/B07V5JTMV9) minimum
- [32GB microSDHC card Class 10](https://www.amazon.com/gp/product/B06XWN9Q99)
- [Raspberry Pi OS Full "Bullseye" 32 bit](https://www.raspberrypi.com/software/) or [64 Bit](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2021-11-08/)

### How about other architectures?
The last build focused on Ubuntu 20.04 LTS on x86_64 can be found on the [SIGbox repo](https://github.com/joecupano/SIGbox)

## Installation

### For the impatient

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

### For the pragmatic

Follow the same instructions as for the impatient but add **base* as an option

```
./SIGpi_installer.sh base
```
This will installbare minimum software to enjoy receiving signals

- RTLSDR
- HackRF
- LimeSDR
- rtl_433
- dump1090
- GQRX
- CubicSDR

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

## Applications and Tools

Total install time will take over three hours because of compile times for vairous components indicates below with an asterisk (*). SDRangel and its dependencies will use half of the time to compile - be patient. Below is a list of software included.

Device Drivers
* [RTL-SDR](https://www.rtl-sdr.com/about-rtl-sdr/) RTL2832U & R820T2-Based *
* [HackRF One](https://greatscottgadgets.com/hackrf/one/) Hack RF One *
* [PlutoSDR](https://wiki.analog.com/university/tools/pluto) *
* [LimeSuite](https://github.com/myriadrf/LimeSuite) *
* [SoapySDR](https://github.com/pothosware/SoapySDR) SoapySDR Library *
* [SoapyRemote](https://github.com/pothosware/SoapyRemote) Use any Soapy SDR Remotely *
* SoapyRTLSDR Soapy SDR Module for RTLSDR *
* SoapyHackRF Soapy SDR Module for HackRF One *
* SoapyPlutoSDR Soapy SDR Module for PlutoSDR *
* GPS client and NTP sync (gpsd gpsd-clients python-gps chrony)

Libraries and Decoders
* [aptdec](https://github.com/Xerbo/aptdec) *        NOAA satellite imagery decoder
* cm256cc *
* [dab-cmdline](https://github.com/JvanKatwijk/dab-cmdline) *   DABD/DAB+
* [mbelib](https://github.com/szechyjs/mbelib) *        P25 Phase 1
* [serialDV](https://github.com/f4exb/serialDV) *      Encode/Decode audio with AMBE3000 based devices (DMR, YSF, D-Star, etc)
* [dsdcc](https://github.com/f4exb/dsdcc) *         Encode/Decode Digital Voice modes (DMR, YSF, D*Star, etc) 
* [sgp4](https://pypi.org/project/sgp4/) *          Used for satellite trakcing given TLE data 
* [rtl_433](https://github.com/merbanan/rtl_433)           Generic data receiver for UHF ISM Bands decoding popular sensors
* [dump1090](https://github.com/antirez/dump1090)           Mode S decoder specifically designed for RTLSDR devices
* [libsigmf](https://github.com/deepsig/libsigmf) *      Used for Signal Metadata Format - sharing of signal data 
* [liquid-dsp](https://github.com/jgaeddert/liquid-dsp) *    Digital Signal Processing (DSP) library 
* [libbtbb](https://github.com/greatscottgadgets/libbtbb) *       Bkuetooth Baseband Library 
* [hamlib 4.4](https://hamlib.github.io/) *    API for controlling a myriad of radios 

SDR Applications
* [GNURadio](https://github.com/gnuradio/gnuradio)
* [GQRX](https://github.com/csete/gqrx)
* [SDRangel](https://github.com/f4exb/sdrangel) *
* [SDR++](https://github.com/AlexandreRouma/SDRPlusPlus) *
* [CubicSDR](https://cubicsdr.com/)        SDR Receiver
* [CygnusRFI](https://github.com/0xCoto/CygnusRFI)        Radio Frequency Interference (RFI) analysis tool

AFSK, FSK, Packet, APRS Communications
* libax25         AFSK baseband audio library for AX.25 packet as used by APRS
* ax25-apps       Command line AX.25 spps
* ax25-tools      AX.25 for daemon interfaces
* [direwolf](https://github.com/wb2osz/direwolf) *  Software “soundcard” AX.25 packet modem/TNC and APRS encoder/decoder
* [HASviolet](https://github.com/hudsonvalleydigitalnetwork/hasviolet/wiki/HASviolet)   LoRa communications on 33cm band (902-928 MHz)

Amateur Radio
* [Fldigi](https://sourceforge.net/p/fldigi/wiki/Home/)    GUI app for CW, PSK, MFSK, RTTY, Hell, DominoEX, Olivia, etc 
* [js8call](http://js8call.com/) JS8 mode
* [QSSTV](http://users.telenet.be/on4qz/index.html)     GUI app for SSTV

Satellite and Geo
* [gpredict](https://github.com/csete/gpredict)        Satellite Tracking with Radio and Antenna Rotor Control
* [xastir](http://xastir.org/index.php/Main_Page)          APRS Station Tracking and Reporting
* [linpac](http://linpac.sourceforge.net/doc/manual.html)          Packet Radio Terminal with Mail Client

Tools
* [Kismet](https://www.kismetwireless.net/)        Wireless sniffer and monitor
* [Wireshark](https://www.wireshark.org/)     Network Traffic Analyzer
* [Audacity](https://www.audacityteam.org/)      Audio Editor
* [PAVU](https://freedesktop.org/software/pulseaudio/pavucontrol/)          PulseAudio Control
* [SPLAT](https://www.qsl.net/kd2bd/splat.html)         RF Signal Propagation, Loss, And Terrain analysis tool for 20 MHz to 20 GHz

## Special Notes

### [CubicSDR](https://github.com/cjcliffe/CubicSDR)

Cross-Platform Software-Defined Radio Application. Used with SoapySDR capable devices such as RTLSDR and HackRF. 
The RPi OS repo package is installed which is the latest version 0.2.5. It is included in the **base** install option. More information available from the [online documentation](https://cubicsdr.readthedocs.io/en/latest/) 

### [CygnusRFI](https://github.com/0xCoto/CygnusRFI)

CygnusRFI is an easy-to-use open-source Radio Frequency Interference (RFI) analysis tool, based on Python and GNU Radio Companion (GRC) that is conveniently applicable to any ground station/radio telescope working with a GRC-supported software-defined radio (SDR). In addition to data acquisition, CygnusRFI also carries out automated analysis of the recorded data, producing a series of averaged spectra covering a wide range of frequencies of interest. CygnusRFI is built for ground station operators, radio astronomers, amateur radio operators and anyone who wishes to get an idea of how "radio-quiet" their environment is, using inexpensive instruments like SDRs.

Menu launches you into a terminal session in the CygnusRFI directory

### [DireWolf](https://github.com/wb2osz/direwolf)

DireWolf needs to be running for APRS and Packet applications to have use the AX0 interface defined in the previou section. You will need to configure your callsign, the soundcard device to use, and whether using PTT or VOX in the **/usr/local/etc/direwolf/direwolf.conf** file. The conf file itself is well documented in how to configure else consult the [DireWolf online docs](https://github.com/wb2osz/direwolf/tree/master/doc).

Because a number of factors go into a successful DireWolf setup with your transceiver, configuration discussion is deferred to the [official DireWolf documentation](https://github.com/wb2osz/direwolf/tree/master/doc).

### [Flarq](http://www.w1hkj.com/FlarqHelpFiles/)

Fast Light Automatic Repeat reQuest is a file transfer application that is based on the ARQ specification capable capable of transmitting and receiving frames of ARQ data via FLDIGI. Program data exchange between FLARQ and FLDIGI is accomplished using a localhost socket interface. The socket interface requires that one program act as the server and the other the client. FLARQ is a client program and FLDIGI is a server program. FLARQ will not execute unless FLDIGI is already running. See the [online documentation](http://www.w1hkj.com/FlarqHelpFiles/) for more info.

### [Fldigi](http://www.w1hkj.com/FldigiHelp/index.html)

Fldigi is a modem program which supports many classic digital modes used by Amateur Radio operators today (CW, RTTY, MFSK, PSK31, and many others). It is used with a USB sound dongle as a simple two-way data modem connected to the microphone and headphone connections of an amateur radio SSB transceiver or an FM two way radio.

The RPi OS repo package is installed which is version 4.1.18. More information available from the [online documentation](http://www.w1hkj.com/FldigiHelp/index.html) For advanced Linux users, a build script is included to download and compile
the most recent version 4.1.20  (pkg_fldigi4120)

### GNURadio 

GNURadio 3.8 is the default install from the RPi OS repo. GNURadio 3.9 is compiled from source. Consult the [online documentation](https://wiki.gnuradio.org/index.php/Main_Page) for usage details.

### [JS8CALL](http://js8call.com/)

S8Call is a derivative of the WSJT-X application, restructured and redesigned for message passing using a custom FT8 modulation called JS8. It is not supported by nor endorsed by the WSJT-X development group.

### [LinPAC](http://linpac.sourceforge.net/overview.php)

Packet radio terminal used for AX.25 commuications.

### Xastir
Xastir is an application that provides geospatial mappng of APRS signals. It needs to configured to use the RF interface provided by DireWolf. You must start Direwolf in a separately terminal window before you start Xastir. Be sure to consult [Xastir online documentation](https://xastir.org/index.php/Main_Page) for more info.

### WSJT-X ... not
As quoted from the [WSJT-site](https://www.physics.princeton.edu/pulsar/k1jt/wsjtx.html) 

"Note: these packages are unlikely to install properly on Linux distributions with required dependencies at lower versions than those on the named distributions. In such cases building from source is the correct way to install WSJT-X."

So we go ahead an build from source and notice it wants to be a snowflake and compile and install its own Hamlib build because of two patches not accepted by Hamlib maintainers. Nevermind how long WSJT-X takes to compile. Since we are SIGINT first we decided to drop WSJT-X this release and let JS8CALL perform said duties. BTW, WSJT-X does not like being installed with JS8CALL given its use of wsjtx-data package.

## Development

Compile output is shared below with that includes info that may be important for changes you wish to make.

### HackRF
```
--   Found libusb-1.0, version 1.0.24
CMake Warning (dev) at /usr/share/cmake-3.18/Modules/FindPackageHandleStandardArgs.cmake:273 (message):
  The package name passed to `find_package_handle_standard_args` (LIBUSB)
  does not match the name of the calling package (USB1).  This can lead to
  problems in calling code that expects `find_package` result variables
  (e.g., `_FOUND`) to follow a certain pattern.
Call Stack (most recent call first):
  cmake/modules/FindUSB1.cmake:39 (FIND_PACKAGE_HANDLE_STANDARD_ARGS)
  libhackrf/CMakeLists.txt:48 (find_package)
This warning is for project developers.  Use -Wno-dev to suppress it.

-- Found LIBUSB: /usr/lib/aarch64-linux-gnu/libusb-1.0.so  
```
### LimeSDR Suite

```
-- Found FLTK: fltk_images;fltk_forms;fltk_gl;fltk  
-- Could NOT find SoapySDR (missing: SoapySDR_DIR)
-- 
-- ######################################################
-- ## LimeSuite enabled features
-- ######################################################
-- 
 * LimeSuiteHeaders, The lime suite headers
 * LimeSuiteLibrary, The lime suite library
 * ConnectionFX3, FX3 Connection support
 * ConnectionFTDI, FTDI Connection support
 * ConnectionXillybus, PCIE Xillybus Connection support
 * LimeSuiteGUI, GUI Application for LimeSuite
 * LimeSuiteExamples, LimeSuite library API examples
 * LimeRFE, LimeRFE support
 * LimeUtilCommand, Command line device discovery utility
 * LimeQuickTest, LimeSDR-QuickTest Utility
 * LimeSuiteDesktop, LimeSuite freedesktop integration
 * LimeSuiteOctave, LimeSuite Octave integration

-- ######################################################
-- ## LimeSuite disabled features
-- ######################################################
-- 
 * ConnectionEVB7COM, EVB+COM Connection support
 * ConnectionSTREAM_UNITE, STREAM+UNITE Connection support
 * ConnectionRemote, Remote Connection support for testing
 * ConnectionSPI, Rasp Pi 3 SPI Connection support
 * SoapySDRLMS7, SoapySDR bindings for LMS7
 * LimeSuiteDocAPI, LMS API Doxygen documentation

-- Install prefix: /usr/local
-- Build timestamp: 2021-12-31
-- Lime Suite version: 20.10.0-g1480bfea
-- ABI/so version: 20.10-1
-- Configuring done
-- Generating done
-- Build files have been written to: /home/pi/SIG/source/LimeSuite/build-dir
```

### SoapySDR

```
-- ######################################################
-- ## SoapySDR enabled features
-- ######################################################
-- 
 * Library, runtime library v0.8.1-g6f97389b
 * Apps, command line applications
 * Tests, library unit tests
 * Docs, doxygen documentation
 * Python, python bindings v2.7.18
 * Python3, python3 bindings

-- ######################################################
-- ## SoapySDR disabled features
-- ######################################################
-- 

-- SoapySDR version: v0.8.1-g6f97389b
-- ABI/so version: v0.8
-- Install prefix: /usr/local
-- Configuring done
-- Generating done
-- Build files have been written to: /home/pi/SIG/source/SoapySDR/build

######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Lib Version: v0.8.1-g6f97389b
API Version: v0.8.0
ABI Version: v0.8
Install root: /usr/local
Search path:  /usr/local/lib/SoapySDR/modules0.8 (missing)
No modules found!
Available factories... No factories found!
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


### HamLib 4.4 Notes

Following library features are enabled with aarch64 build

```
----------------------------------------------------------------------

 Hamlib Version 4.4 configuration:

 Prefix 	/usr/local
 Preprocessor	gcc -E 
 C Compiler	gcc -g -O2 
 C++ Compiler	g++ -std=c++11 -g -O2

 Package features:
    With C++ binding		    yes
    With Perl binding		    no
    With Python binding 	    no
    With TCL binding		    no
    With Lua binding		    no
    With rigmem XML support	    no
    With Readline support	    yes
    With INDI support		    no

    Enable HTML rig feature matrix  no
    Enable WinRadio		    yes
    Enable USRP 		    no
    Enable USB backends 	    yes
    Enable shared libs		    yes
    Enable static libs		    yes

-----------------------------------------------------------------------
```

## What Else
Yes, I know there are more apps installed. There is no short-cut and must defer you to the documentation on their respective sites

