## Settings
Settings are found at `/mnt/WRdisk/settings.txt`.<br/>
The `/mnt/WRdisk/` location is the only folder which can be written even with the overlay function active. All the other folders will not hold their data after a reboot. See the [overlay](https://github.com/Qengineering/YoloCam/wiki/Overlay) item for more information.<br/><br/>
:point_right: Because the settings are loaded during booting, changes will not take effect until you restart the YoloCam.<br><br>
![output image](https://qengineering.eu/images/WRdiskYoloCam.png)<br/><br/>
You have the following settings:<br/>

| Setting | GPIO | email | Default | Description |
| ------- | :---: | :---: | :---: | ----------- |
| [Section1] |:heavy_check_mark:|:heavy_check_mark:| | Identifier, don't change. |
| cam_name | |:heavy_check_mark:| name_ID |The camera ID will appear in your emails (in case you have more cameras active). |   
| email | |:heavy_check_mark:| none | Your personal e-mail address where the e-mails will be sent. `None` disables email notifications. |
| gmail | |:heavy_check_mark:| johndoe@gmail.com | Your Gmail account is used for storage and re-directing emails. |
| recording | |:heavy_check_mark:| 1 | `1` enables recording, `0` disables recording. |
| rec_prolong | |:heavy_check_mark:| 10 | Extends the recording by `x` seconds after an event.<br/>It avoids a succession of tiny recordings: the postman rings - the postman leaves (to check the back door) - the postman comes back on the scene (no one at the back door) - the postman leaves (writes a note in his car) - the postman comes back - and so on.|
| rec_max_time | |:heavy_check_mark:| 3600 | Maximum duration of a recording in seconds. Zero (0) disables the limitation. |
| no_sec_mail | |:heavy_check_mark:| 90 | After an email is sent, no second email within `x` seconds.<br/>(No need for an avalanche of emails once your kid has let the dog loose in the backyard). |
| gdrive | |:heavy_check_mark:| 1 |  `1` enables Gdrive storage, `0` disables storage. |
| up_and_del | |:heavy_check_mark:| 1 | `1` deletes a recording from the Raspberry Pi (SD card or USB stick) once uploaded to Gdrive. Recordings are temporarily stored in `/dev/shm/rec/`. Highly recommended!<br/>`0` saves all recordings in `/home/pi/Videos`. Stops recording when 95% of the available memory is used, to prevent your Raspberry PI from crashing due to memory shortage. |
| print_out |:heavy_check_mark:|:heavy_check_mark:| 1 | `1` prints the detected objects on the terminal screen, `0` disables printing. |
| show_out |:heavy_check_mark:|:heavy_check_mark:| 1 | `1` shows camera recording with objects on Rpi, `0` hides the window. |
| guard_temp |:heavy_check_mark:|:heavy_check_mark:| 1 |`1` activates overheating protection (above 75 °C, fewer frames are analyzed), '0' disables protection.|
| [mjpeg_port](https://github.com/Qengineering/YoloCam/wiki/Remotely-view-the-camera-images) |:heavy_check_mark:| | 0 | Port number for remote viewing with a browser in your network.<br>`0` disables the function. |
| alive |:heavy_check_mark:|:heavy_check_mark:| 1 |  `1` enables software watchdog. Highly recommended! `0` disables the watchdog. |

