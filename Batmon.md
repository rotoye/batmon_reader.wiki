# Batmon features :
* Inbuilt Coulomb counting for accurate power draw (and hence power remaining) for the cells
* Accurate monitoring of individual cell voltage ( precise to 50mV or better) 

* Onboard temperature monitoring + extra optional temperature probes for accurate measurement of battery temperature in harsh weather.

* 9gm weight 

* Connects to Pixhawk i2c bus with stock firmware to read total battery voltage, temperature, current. Custom pixhawk firmware enables monitoring cell voltages and many other battery parameters.

* Low current onboard cell balancing. 

* Switchable low-power led display for convenient display of battery vitals (~3mA / 40V with display on)

* Flashing green/orange/red indicators to indicate battery health for easy software and battery management. 

Wiring diagram can be seen here: https://github.com/rotoye/batmon_reader/tree/ArduinoAsMaster/HARDWARE1. 
![](https://storage.ning.com/topology/rest/1.0/file/get/641584426?profile=original)