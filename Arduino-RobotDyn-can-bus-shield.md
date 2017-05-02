#RobotDyn CAN bus Shield  

Currently own, this is my main board partly due to it being my first board. Second it supports full speed writing to SD card with the SDFat library.

Purchased From [Aliexpress](https://www.aliexpress.com/item/CAN-BUS-Shield-for-Arduino/32569554666.html)  

[Manufacturer page (english)]{http://robotdyn.com/catalog/shields/can_bus_shield_for_arduino/)  

[Manufacturer page (Russian)](http://robotdyn.ru/catalog/shields/can_bus_shield_for_arduino/)

Because information on the English site is very lacking I have translated the information from the Russian page and have included it here.

###Information from Russian page  
Controller Area Network CAN is a communication standard intended for communicating the microcontroller and internal devices (ECU) of a car. Essentially, the CAN bus connects all the devices (ECUs) in the vehicle to communicate with each other.
The CAN-BUS is connected to the car via a standard 9-pin D-Sub connector. To which you can connect the OBD-II cable.
To work on the CAN-BUS interface, the board has MCP2515 (CAN-controller) and MCP2551 (CAN-transceiver) chips installed.
To manage CAN-BUS, use the plug-in libraries in the IDE Arduino.
Also on the board is a module for working with microSD cards. That will allow you to save data to files on the card, and read files and transfer data via the CAN bus.
To work with the MicroSD card module, we used the CD4050 buffer for 5V-3.3V signal conversion (SD cards use 3.3V, power is taken from Arduino Mega). This gives greater signal stability at high read / write speeds (as opposed to using resistors that change the signal characteristic).
The MicroSD card module uses the SPI interface and the Arduino D9, D11, D12, D13 pins. Detailed instructions on the back of the board.
The CAN controller also uses pins, D11, D12, D13. To switch data streams between devices, use the control pins D9 (MicroSD-reader) and D10-CAN-controller).
In addition, the board has I2C connectors, a serial UART and a GPS module connector.
Since the GPS module operates on UART, and in order to avoid conflicts in the operation of other devices connected to contacts 0 (RX), 1 (TX), we added a switch to pins 3 and 4.
The board is fully assembled and ready for use.
The OBD-II cable is not included.
* Please note that in some cars there are several CAN-outputs, and some of them are blocked by the manufacturer. In this case, for connection, search for 2 wires of a twisted pair - CANH and CANL.