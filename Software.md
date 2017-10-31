![](https://github.com/floripasat/grs/blob/master/doc/fsat-grs-window.png)

## Dependencies

* libgtkmm-3.0-dev
* gnuradio
* gr-osmosdr

## GUI Design

* Glade 3.18.3

## Building

In the main directory, run the following command:

> make -j4

The compiled executable will be in a directory called "build".

If you want to compile to a different directory, you can use the following command:

> make -j4 BUILD_DIR=\<dir\>

## Tested SDRs

* RTL-SDR 820T2
* FunCube Dongle Pro+ (With a sample rate of 192 ksps)
