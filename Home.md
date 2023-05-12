# Welcome to the YoloCam wiki!
![output image]( https://qengineering.eu/images/YoloCamAdGitAd.webp )
The AI camera with live feed, email notification, Gdrive storage and event-triggered GPIO/URL.<br><br>
## Legacy camera stack
Please note all YoloCam variants work with the old camera stack, not the new libcamera software.<br>
We had to together a jigsaw puzzle to squeeze all the functionality into Raspberry Pi's limited resources.<br>
FFmpeg is the only streamer that uses the RPI's GPU, leaving the CPU free for deep learning tasks.<br>
However, FFMpeg, not yet being upgraded to Bullseye, forces us to reactivate the 'old' legacy video stack.
