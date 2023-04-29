---

![output image](https://qengineering.eu/github/NoGPIO.png)

---

:point_right: **If you use our image it's already installed.**<br/><br/>
Gdrive is a command-line tool for managing your Google Gdrive from the Raspberry Pi.<br/>
It is already installed. Please continue with the [Google authorization](https://github.com/Qengineering/YoloCam/wiki/Gdrive-installation/_edit#authorization-key).<br/><br/>
If you want to install Gdrive on another RPi, follow the steps below.<br/>
Start with the installation of Rust.<br/>
```
$ curl https://sh.rustup.rs -sSf | sh
```
Select the default option 1 and once completed, check the installation.
```
$ rustc –version
$ cargo –version
```
The next step is building gdrive.<br>
Start by checking the size of swap memory (`$ free -m`). It needs to be 2 GByte or more.<br>
If required, enlarge the space by the the following commands.
```
$ sudo nano /etc/dphys-swapfile
# set CONF_SWAPSIZE=2048 
# save with <Ctrl><X>, <Y>, <Enter>
```
Now, with sufficient memory available, build the gdrive executable.
```
$ cd ~/gdrive
$ cargo build --release
$ sudo cp ./gdrive /usr/local/bin
```
## Authorization key
The next step is getting the authorization key from Google. With the key in place, you can access your Gdrive.<br/>
The key is only valid for the current Raspberry Pi and will be stored at `/home/pi/.config/gdrive3` <br/>
![output image]( https://qengineering.eu/github/GoogleConfig2.webp )<br/>
Note that everyone with access to this file has access to your Gdrive. Be careful.<br/><br/>
:point_right:The whole procedure involves **many** steps. Follow the guide carefully.<br><br>
**1** Start with making a new project in [Google Cloud Console](https://console.cloud.google.com/).<br>
![output image]( https://qengineering.eu/github/GoogleNewProjectBuy.webp )<br/><br/>
![output image]( https://qengineering.eu/github/GoogleNewProjectBuy2.webp )<br/><br/>
Or<br>
![output image]( https://qengineering.eu/github/GoogleNewProject.webp )<br/><br/>
**2** Give the project a name, like YoloCam.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject2.webp )<br/>
Wait a few second until the project is created by Google.<br><br>
**3** Select your project.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject3.webp )<br/><br/>
**4** Select your project.<br>


Give the command `$ gdrive about` and copy-paste the URL in your browser.<br/>
![output image]( https://qengineering.eu/images/Gdrive_About.webp )<br/><br/>
After logging into your Google account, you will be asked if you want to give your project access to the gdrive.<br/>
![output image]( https://qengineering.eu/images/GdriveAllow.jpg )<br/>
![output image]( https://qengineering.eu/images/GdriveCode.jpg )<br/>
Once allowed, you get a unique code that can be copy-pasted back to the terminal screen.<br/>
![output image]( https://qengineering.eu/images/Gdrive_Key.webp )<br/><br/>
Now your gdrive is up and running. You can test it with the `$ gdrive list` command.

---

![output image](https://qengineering.eu/github/NoGPIO.png)

---

:point_right: **If you use our image it's already installed.**<br/><br/>
Gdrive is a command-line tool for managing your Google Gdrive from the Raspberry Pi.<br/>
It is already installed. Please continue with the [Google authorization](https://github.com/Qengineering/YoloCam/wiki/Gdrive-installation/_edit#authorization-key).<br/><br/>
If you want to install Gdrive on another RPi, follow the steps below.<br/>
Start with the installation of Rust.<br/>
```
$ curl https://sh.rustup.rs -sSf | sh
```
Select the default option 1 and once completed, check the installation.
```
$ rustc –version
$ cargo –version
```
The next step is building gdrive.<br>
Start by checking the size of swap memory (`$ free -m`). It needs to be 2 GByte or more.<br>
If required, enlarge the space by the the following commands.
```
$ sudo nano /etc/dphys-swapfile
# set CONF_SWAPSIZE=2048 
# save with <Ctrl><X>, <Y>, <Enter>
```
Now, with sufficient memory available, build the gdrive executable.
```
$ cd ~/gdrive
$ cargo build --release
$ sudo cp ./gdrive /usr/local/bin
```
## Authorization key
The next step is getting the authorization key from Google. With the key in place, you can access your Gdrive.<br/>
The key is only valid for the current Raspberry Pi and will be stored at `/home/pi/.config/gdrive3` <br/>
![output image]( https://qengineering.eu/github/GoogleConfig2.webp )<br/>
Note that everyone with access to this file has access to your Gdrive. Be careful.<br/><br/>
:point_right:The whole procedure involves **many** steps. Follow the guide carefully.<br><br>
**1** Start with making a new project in [Google Cloud Console](https://console.cloud.google.com/).<br>
![output image]( https://qengineering.eu/github/GoogleNewProject.webp )<br/><br/>
**2** Give the project a name, like YoloCam.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject2.webp )<br/>
**3** Wait a few second until the project is created by Google.<br><br>
**4** Select your project.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject3.webp )<br/><br/>
**4** Select your project.<br>


Give the command `$ gdrive about` and copy-paste the URL in your browser.<br/>
![output image]( https://qengineering.eu/images/Gdrive_About.webp )<br/><br/>
After logging into your Google account, you will be asked if you want to give your project access to the gdrive.<br/>
![output image]( https://qengineering.eu/images/GdriveAllow.jpg )<br/>
![output image]( https://qengineering.eu/images/GdriveCode.jpg )<br/>
Once allowed, you get a unique code that can be copy-pasted back to the terminal screen.<br/>
![output image]( https://qengineering.eu/images/Gdrive_Key.webp )<br/><br/>
Now your gdrive is up and running. You can test it with the `$ gdrive list` command.