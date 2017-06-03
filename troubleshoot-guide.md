* When joystick is connected and debug prints as "Start" and no event output try changing the uC selection in Arduino IDE.

* wifi module prints put some exceptions with 
`Exceptions (0)`
`epc1 : address , epc2 : address`
Was due to power issue. Battery was down. once connected to power source it is working.

---


* To be confirmed 
ESP8266 is getting interfered by servo rotation(sudden large angles), probable EMC issue, running on ext power source
https://github.com/esp8266/Arduino/issues/1372#issuecomment-274309974  

---