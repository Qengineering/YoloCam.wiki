---

![output image](https://qengineering.eu/github/NoEmail.png)

---
The GPIO version supports IP cameras. Now you can equip your monitor camera with a warning system!<br><br>
Any GStreamer protocol can be used, such as RTSP, UDP or TCP.<br>
As the underlying mechanism, we use our [RTSP-OpenCV repo](https://github.com/Qengineering/RTSP-with-OpenCV).<br><br>
:point_right: Do not use high resolution streams. YoloCam works internally with 416x416 images. No need to send time consuming large frames.<br><br>
Some examples. Please note the absence of quotation marks and the usual `cv::CAP_GSTREAMER` parameter.
#### RTSP
```
rtsp://192.168.178.129:8554/test/
```
#### UDP
```
udpsrc port=5200 ! application/x-rtp, media=video, clock-rate=90000, payload=96 ! rtpjpegdepay ! jpegdec ! videoconvert ! appsink
```
#### TCP
```
tcpclientsrc host=192.168.178.129 port=5000 ! jpegdec ! videoconvert ! appsink
```
## RaspiCam
If you give `none` or a blank as the address, the YoloCam uses the RaspiCam. It is the default setting.