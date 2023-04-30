---

![output image](https://qengineering.eu/github/NoGPIO.png)

---

:point_right: **If you use our image it's already installed.**<br/><br/>
Gdrive is a command-line tool for managing your Google Gdrive from the Raspberry Pi.<br/>
It is already installed. Please continue with the [Google authorization](https://github.com/Qengineering/YoloCam/wiki/Gdrive-installation/#authorization-key).<br/><br/>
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
$ git clone https://github.com/glotlabs/gdrive.git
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
### 1 Start with making a new project in [Google Cloud Console](https://console.cloud.google.com/).<br>
![output image]( https://qengineering.eu/github/GoogleNewProjectBuy.webp )<br/><br/>
![output image]( https://qengineering.eu/github/GoogleNewProjectBuy2.webp )<br/><br/>
Or<br>
![output image]( https://qengineering.eu/github/GoogleNewProject.webp )<br/><br/>
### 2 Give the project a name, like YoloCam.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject2.webp )<br/>
Wait a few second until the project is created by Google.<br><br>
### 3 Select your project.<br>
![output image]( https://qengineering.eu/github/GoogleNewProject3.webp )<br/><br/>
### 4 Go to Google Drive Api under marketplace.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi.webp )<br/><br/>
### 5 Enable the Google Drive Api.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi2.webp )<br/><br/>
### 6 Select the menu option _credentials_ and click _configure consent screen_.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi3.webp )<br/><br/>
### 7 Select _external_ and click _create_.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi4.webp )<br/><br/>
### 8 Give a name and email adresses.<br>
The first email address is always your Gmail. Other addresses are not possible.<br>
The second one can be any valid email address. Google notifies you when the project changes.<br>
If you want, you can upload a logo, it's not required.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi5c.webp )<br/><br/>
### 9 Add a scope.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi6.webp )<br/><br/>
### 10 Select ..auth/drive and ..auth/drive.metadata.readonly.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi7.webp )<br/>
![output image]( https://qengineering.eu/github/GoogleDriveApi8b.webp )<br/>
### 11 Save and continue.<br>
![output image]( https://qengineering.eu/github/GoogleDriveApi9.webp )<br/>
### 12 Give the user email address.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi1.webp )<br/>
### 13 Save and continue.<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi2.webp )<br/>
### 14 Select OAuth client ID.<br>
Click menu item `Credentials` - `Create credentials` - `OAuth client ID`<br>
![output image]( https://qengineering.eu/github/GoogleDriveBpi3.webp )<br/>




Give the command `$ gdrive about` and copy-paste the URL in your browser.<br/>
![output image]( https://qengineering.eu/images/Gdrive_About.webp )<br/><br/>
After logging into your Google account, you will be asked if you want to give your project access to the gdrive.<br/>
![output image]( https://qengineering.eu/images/GdriveAllow.jpg )<br/>
![output image]( https://qengineering.eu/images/GdriveCode.jpg )<br/>
Once allowed, you get a unique code that can be copy-pasted back to the terminal screen.<br/>
![output image]( https://qengineering.eu/images/Gdrive_Key.webp )<br/><br/>
Now your gdrive is up and running. You can test it with the `$ gdrive list` command.