## Watchdog.

It might happen that your Raspberry Pi stops working for no reason at all. The screen is frozen, mouse nor the keyboard is working.<br>
Even our _Alive_ safeguard can't restart the Rpi.<br>
That's why we advise you to use the watchdog found in the Raspberry Pi hardware; it's the only way to get the RPi up and running again.<br>

### Install the watchdog.

1) Enable the watchdog in the configuration by adding an extra line at the end.<br>
```
$ sudo nano /boot/config.txt
# add 
dtparam=watchdog=on
# save and close with <Ctrl>+<X>, <Y>, <Enter>
```
![image](https://github.com/Qengineering/YoloIP/assets/44409029/04794ff7-dc4b-4d7e-927e-772d1ea995c3)<br/><br/>

2) Download the watchdog.<br>
```
$ sudo apt-get update
$ sudo apt-get install watchdog
```

3) Configure the watchdog.<br>
```
$ sudo nano /etc/watchdog.conf
# enable the device
watchdog-device = /dev/watchdog
# uncomment max load
max-load-1 = 24
```
![image](https://github.com/Qengineering/YoloIP/assets/44409029/9c760ae6-185b-4990-8c32-f9bd0fe215b5)<br>
![image](https://github.com/Qengineering/YoloIP/assets/44409029/a4a14b7e-8f8b-4b2c-8549-1bbe4d8d1aa8)<br><br>

4) Enable the service.<br>
```
$ sudo systemctl enable watchdog
$ sudo systemctl start watchdog
$ sudo systemctl status watchdog

```

5) Success!<br/>
![image](https://github.com/Qengineering/YoloIP/assets/44409029/ccdfd91b-e4bf-42b3-a594-16917474a88c)<br><br>
