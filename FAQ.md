**1. What is GRS? What is it for?**    
Ground Station (GRS) is the communication module of FloripaSat I on Earth. It's responsible for communicating with the satellite and receiving information about how it is working. 

**2. How to send a command to the satellite?**  
First of all, GRS must switch from reception to transmission on UHF band.

**3. How to clone our Ground Station to another user?**    

**4. How does Ground Station communicate with the satellite?**  
The ground station must use the USRP B210 SDR to communicate with FloripaSat.

**5. Which frequencies are used by Ground Station?**  
    The frequencies used are:  
*    144-148 Mhz to beacon;
*    435-438 Mhz to telemetry.

**6. What is the minimum power needed to transmit from Ground Station?**  
The ground station must transmit at least 40 W on telecommand.
 
**7. What kind of signals the Ground Station receives?**  
The ground station must receive:
* Voltage, current and charge of batteries;
* Voltage and current of solar panels;
* Accelerometer, gyroscope and system time of OBDH;
* Energy level, imu, usD, RUSH, EPS and Antenna System of Satellite Status;
* nGHam Packets packet Statics;
* AX25 Packets Static.

**8. What modulation/protocol is used?**  
This module shall modulate and demodulate information using GFSK. The TT&C beacon shall transmit packets in both NGHam and AX.25 protocols. It's important to have two protocols to compare the performance.

**9. What is the transmission rate to send a command?**  
The ground station must be able to send data at a rate of 2400 bps.

**10. What is the transmission rate to receive a command?**  
The ground station must be able to receive data at a rate of 1200 and 2400 bps.

**11. What company is Ground Station licensed?**  
The ground station should be licensed by ANATEL and be responsible by radioamateur class A.

**12. How does ground Station receive the beacon data?**  
The downlink is composed by telemetry and beacon signals.  To receive,  first of all, it should track a specific satellite and know its schedule passed by GPredict (this case at Florianópolis) and position the antenna. The signals can be caught and visualized in real time or off-line for aftermost analysis. 