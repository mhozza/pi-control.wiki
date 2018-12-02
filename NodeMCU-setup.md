https://nodemcu.readthedocs.io/en/master/
# Flashing
## Requirements
* [nodemcu-pyflasher](https://github.com/marcelstoer/nodemcu-pyflasher)
* [cloud builder](https://nodemcu-build.com/)
## Firmware modules
* **am2320**
* color_utils
* cron
* encoder
* file
* gpio
* http
* **i2c**
* **net**
* node
* pwm
* **sjson**
* tmr
* uart
* **wifi**
* wifi_monitor
## Flashing
* Firmware: integer  
* Baud rate: 115200  
* Flash mode: DIO  
* Erase flash: Yes  
# Setup
## Wifi
```lua
config = {
    ssid='ssid',
    pwd='pswd'
}
wifi.setmode(wifi.STATION)
wifi.sta.config(config)
print(wifi.sta.getip())
```