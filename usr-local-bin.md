## /usr/local/bin
![output image]( https://qengineering.eu/images/UsrLocalBinYoloCam2.png )<br/><br/>
The programs found at `/usr/local/bin`
| Program | GPIO | email | Description |
| ------- | :---: | :---: | ----------- |
| Alive |:heavy_check_mark:|:heavy_check_mark:| The software watchdog. |
| gdrive ||:heavy_check_mark:| Google Drive command line tool. |
| gpio |:heavy_check_mark:|| WiringPi software. |
| Google.sh ||:heavy_check_mark:| Script for uploading and removing recordings. |   
| MkRecDir.sh ||:heavy_check_mark:| Makes the recordings folder. |
| opencv_ |:heavy_check_mark:|:heavy_check_mark:| OpenCV executables (don't remove). |
| setup_vars_opencv4.sh |:heavy_check_mark:|:heavy_check_mark:| OpenCV script (don't remove). |
| StartCam.sh |:heavy_check_mark:|:heavy_check_mark:| Start script, see [auto start](https://github.com/Qengineering/RPiMotionCam/wiki/Auto-start#auto-start). |
| YoloCamRpi |:heavy_check_mark:|:heavy_check_mark:| The YoloCam application. |

### Google.sh
```
#!/bin/sh

# wait 3 Sec to stop the recorder
sleep 3
# copy the file
gdrive files upload $1
# see if we need to delete the original
if [ $2 -eq 1 ]; then
    rm $1
fi
```
### MkRecDir.sh
```
#!/bin/sh
if [ ! -e $1 ]; then
    sudo mkdir -p $1
    sudo chown -R www-data:www-data $1
    sudo chmod -R a+rwx $1
fi
```
### StartCam.sh
```
#!/bin/sh
sleep 10
YoloCamRpi
```
Of course, all three scripts need to be executable.
```
sudo chmod 755 /usr/local/bin/Google.sh
sudo chmod 755 /usr/local/bin/MkRecDir.sh
sudo chmod 755 /usr/local/bin/StartCam.sh
```