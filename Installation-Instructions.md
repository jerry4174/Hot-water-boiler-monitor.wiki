* Connect monitor together according to [Wiring Diagram](https://github.com/jerry4174/Hot-water-boiler-monitor/wiki/Wiring-Diagram)
* Don't connect the power supply to the boiler yet!
* Boot Raspberry Pi3 and create Python directory under /home/pi.
* Load boiler.py program to the directory /home/pi/Python.
* Install adafruit-circuitpython-ads1x15 package for ADS1115.
* Start in Raspberry menu Thonny Python IDE and load the boiler.py from the /home/pi/Python directory.
* Run the program. You should get the name of a log file with format DDMMhhmm.log
* Switch on the power supply: You should see a message like On, YYYY.MM.DD hh:mm:ss.
* Switch off the power supply: You should see a message like Off, YYYY.MM.DD hh:mm:ss.
* If the switching is not correctly working, please adapt Threshold voltage in the line 39 and 47:  
  Threshold voltage is 2V here, depends on signal power supply.
  - The device is switched on:  
      if float(volts) > 2 and boiler1 == "off":  
  - The device is switched off:        
      elif float(volts) < 2 and boiler1 == "on":  
* So you can test the monitor without boiler. Check the log file for the switching results.
* Everything is working, so you can [Go Live!](https://github.com/jerry4174/Hot-water-boiler-monitor/wiki/Go-Live!)
    
