1. What is GRS? What is for?    
Ground Station (GRS) is the communication module of FloiripaSat I on Earth. Its responsible to communicate with satellite and receive information about how is working. 

2. How to send a command to the satellite?  
First of all, GRS must switch from reception to transmission on UHF band.

3. How to clone our Ground Station to another user?    

4. How Ground Station communicate with satellite?  
The ground station must use the USRP B210 SDR to communicate with FloripaSat.

5.  Which frequencies are used by Ground Station?  
    The frequencies used are:  
*    144-148 Mhz to beacon;
*    435-438 Mhz to telemetry.

6. What is the minimum power needed to transmit from Ground Station?  
The ground station must transmit at least 40 W on telecommand.
 
7. What kind of signals the Ground Station receive?  
The ground station must receive:
* Voltage, current and charge of batteries;
* Voltage and current of solar panels;
* Accelerometer, gyroscope and system time of OBDH;
* Energy level, imu, usD, RUSH, EPS and Antenna System of Satellite Status;
* nGHam Packets packet Statics;
* AX25 Packets Static.

8. What modulation/protocol is used?  
This module shall modulate and demodulate information using GFSK. The TT&C beacon shall transmit packet in both NGHam and AX.25 protocols. It's important to have two protocols to compare the performance.

9. What is the transmission rate to send a command?  
The ground station must be able to send data at a rate of 2400 bps.

10. What is the transmission rate to receive a command?  
The ground station must be able to receive data at a rate of 1200 and 2400 bps.

11. What company is Ground Station licensed?  
The ground station should be licensed by ANATEL and be responsible by radioamateur class A.

12. How ground Station receive the beacon data?  
The downlink is composed by telemetry and beacon signals.  To receive,  first of all, it should track a specific satellite and kwon the it schedule pass by GPredict (this case at Florianópolis) and position the antenna. The signals can be caught and visualize on real time or off-line for aftermost analysis. The ground station reception must be on all the time, and should be send telecommands when FloripaSat pass on Florianópolis view using the RTL-SDR dongle to receive the beacon data.