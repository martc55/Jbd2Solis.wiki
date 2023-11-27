![Finished Project](jbd2Solis/Image_Project.jpg)
Simple Bridge between JBD BMS with a DIY Battery and Solis Hybrid inverter using Pylontech CAN bus protocol.

I wanted to send the State of Charge (SoC) of the battery to the inverter to give greater control. I have a DIY 16 cell LiFePO4 battery (about 4.5kWh). The BMS used is the JBD-SP25S003-L16S-100A and a Solis inverter RHI-3K-48ES-5G.
Using Arduino Nano, MCP2515 module and a RS485 to UART mode and Pylontech CAN protocol I was able to communicate with the inverter.
