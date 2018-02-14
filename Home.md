# FloripaSat GRS Wiki
Ground Station (GRS) is the communication module of FloiripaSat I on Earth. Its responsible to communicate with satellite and receive information about how is working. GRS is composed of hardware and software. The components include antenna, transceiver, filters, amplifiers and a personal computer with orbital-prediction software, encode e decode data.


## Software
Once the data was received, some information may be converted to understandable information, since the data is send in raw form.    
To interpretation data, we use the FloripaSat Packet Analyzer software. It can receive in real time or get a file on computer. For while, it is possible decode raw, NGHam or AX.25 packets and some data of EPS module. See in image below.

![](https://github.com/floripasat/grs/blob/master/doc/fsat-grs-window.png)

## Hardware

* RTL-SDR 820T2
* FunCube Dongle Pro+
* USRP
* Folded Yagi UHF Band Antenna
* VHF Band Antenna (Soon)
