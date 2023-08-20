---

![output image](https://qengineering.eu/github/NoEmail.png)

---

:point_right: **If you use our image it's already installed.**<br/><br/>
WiringPi is an easy-to-use interface to the GPIO pins on your Raspberry Pi.<br/>
However, with the move to Bullseye, WiringPi is obsolete and no longer available.<br/>
Fortunately, there is a more or less 'official' WiringPi repo we can use.<br/>
It is not clear whether all functionality (such as interrupts and i2c) still works flawlessly on a Bullseye OS.<br/>
At least the GPIO pins do.<br/><br/>
The installation is straightforward.
```
$ git clone https://github.com/WiringPi/WiringPi.git
$ cd WiringPi
$ ./build
```
