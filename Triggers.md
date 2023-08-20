## Trigger
A trigger warns you when a particular object is detected. There are three types of triggers.
- An email trigger that sends you an email.
- A recording trigger that starts a recording.
- A GPIO trigger sets a GPIO output pin high (or low).

The first two are available in the email version, the latter only on the GPIO YoloCam.<br/>
Different triggers can be combined. <br/><br/>
The trigger files are found at `/mnt/WRdisk/`.<br/>
The `/mnt/WRdisk/` location is the only folder which can be written even with the overlay function active. All the other folders will not hold their data after a reboot. See the [overlay](https://github.com/Qengineering/YoloCam/wiki/Overlay) item for more information.<br/><br/>
:point_right: Because the triggers are loaded during booting, changes will not take effect until you restart the YoloCam.<br><br>
![output image](https://qengineering.eu/images/WRdiskYoloCam.png)<br/><br/>

### Recording trigger
Recoding triggers are listed in the comma-separated `TrigRec.csv` file. The file has the following structure.<br/>
| Label | Probability | Move |Area|
| ----  | ----------- | ---- | -- |

**Label**<br/>&nbsp;&nbsp;&nbsp;&nbsp;One of 80 different objects to detect. For example 'car' or 'horse'. Upper or lower case doesn't matter.<br/>
**Probability**<br/>&nbsp;&nbsp;&nbsp;&nbsp;The probability indicates how well the object is recognized. The lower this number, the more likely a mistake occurs, for instance, a car instead of a truck.<br/>
**Move**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Indicates the movement of the object. The parameter allows you to filter out static objects, for example, parked cars. Zero (0) disables the parameter.<br/>
**Area**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Represents the ratio of the area of the recognized object to the entire image. Very small objects of a few pixels can be filtered out in this way.
#### Record csv example
```
person , 50 , 10.5 , 0.5  
car    , 50 , 20.0 , 0.8   
bicycle, 50 , 5.5 , 0.5 
```
A recording can start when a person, a car or a bicycle is recognized in the camera scene.<br/>
Each object needs to fulfil additional conditions before it fires a trigger. First, they all have a minimal 50% probability.<br/>
The second condition is movement. A person has to move 10.5%, a car 20.0% and a bicycle only 5.5%. These figures are found by trial and error.<br/>
The last condition is the size of the scene. A person needs to occupy 0.5% of the scene (640 x 480 x 0.005 = 1536 pixels). Smaller sizes are too unreliable.<br/>
A car needs to be 0.8% before it's been detected. And a bicycle 0.5% again.<br/><br/>
As soon as a trigger is activated, a recording is started, if no recording was already running.<br/>
The recording stops when all triggers are inactive or when the maximum record duration is met (setting _rec_max_time_).<br/>
Note, the recording will prolong some extra seconds (setting _prolong_).<br/><br/>
There may be more identical objects detected, five cars for instance. In that case, each object is tested individually against the trigger conditions. As soon as one meets, the trigger fires.

### Email Trigger
Email triggers are listed in the comma-separated `TrigMail.csv` file. The file has the following structure.<br/>
| Label | Probability | Move |Area|Prio |
| ----  | ----------- | ---- | -- | --- |

**Prio**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Prioritize the events. A higher priority event can still send an email even if sending is blocked by a lower priority trigger. Remember, once an email is sent, there is a brief time before the next email can be sent, set by the setting _no_sec_mail_. This blocking mechanism is now governed by the priority scheme.
#### Email csv example
```
person , 50 , 10.5 , 0.5 , 2  
person , 50 , 10.5 , 50.0 , 10 
car    , 50 , 20.0 , 0.8 , 1  
truck  , 50 , 20.0 , 0.8 , 1  
bicycle, 50 , 5.5 , 0.5 , 2 
```
Almost identical to the recording triggers. Only in this case we add the extra _prio_ parameter.<br/><br/>
An email is sent when a car or a truck enters the scene. At that time, sending a second email is temporarily blocked.<br/>
As explained above, only a trigger with a higher prio (person or bicycle) can overrule the blockage.<br/><br/>
In this example, you see two definitions for a person. The first rule refers to daily events, such as passers-by at a distance, given the area condition of 0.5. The second rule describes a person filling the entire image (area > 50). Say, someone at your door. Give this rule a very high prio, and you are sure an email will always send to you.<br/><br/>
Since the trigger algorithm ignores the _prio_ condition, you can use the email CSV list for your recordings if you prefer.<br/><br>
Preview of an email. In the diagram, Prio 0 means not active.<br>
![output image](https://qengineering.eu/images/EmailExampleYoloCam2.png)<br/><br/>

### GPIO Trigger
GPIO triggers are listed in the comma separated `TrigGPIO.csv` file. The file has the following structure.<br/>
| Label | Probability | Move |Area|Delay|Prolong|Pin|Inv|
| ----  | ----------- | ---- | -- | --- | ----- | --- | --- |

**Delay**<br/>&nbsp;&nbsp;&nbsp;&nbsp;The delay value indicates how many seconds an object must be detected before a pin becomes active. You do not want a one-time glitch to set a trigger.<br>
**Prolong**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Prolong indicates the time in seconds how long a pin remains active if the object is no longer detected.<br>
**Pin**<br/>&nbsp;&nbsp;&nbsp;&nbsp;The pin associated with the defined trigger. Pin numbers according to WiringPi.<br>
**Inv**<br/>&nbsp;&nbsp;&nbsp;&nbsp;Inv=0 pin is active high | Inv=1 pin is active low.
#### GPIO csv example
```
person, 50 , 0 , 0.5 , 1 , 5 , 7 , 0 
car   , 50 , 2.5 , 0.5 , 0 , 5 , 8 , 1  
```
Two rules. The first set pin 7 (`Pin=7`) high (`Inv=0`) when a person is detected. The person must be in the picture for at least 1 second (`Delay=1`). The pin remains high for 5 seconds when no person (or persons) are recognized (`Prolong=5`). The person may stand still (`Move=0`).<br>
The second rule set pin 8 (`Pin=8`) low (`Inv=1`) when a driving car is detected.<br><br>

### URL Trigger
URL triggers are listed in the comma-separated `TrigGPIO.csv` file. The file is identical to the GPIO structure with two supplementary fields.<br/>
| Label | Probability | Move |Area|Delay|Prolong|Pin|Inv|URL on|URL off|
| ----  | ----------- | ---- | -- | --- | ----- | --- | --- | --- | --- |

**URL on**<br/>&nbsp;&nbsp;&nbsp;&nbsp;The URL address used when a trigger is set active.<br>
**URL off**<br/>&nbsp;&nbsp;&nbsp;&nbsp;The URL address used when a trigger resets after being set active.
#### URL csv example
```
person, 50 ,    0 ,  0.5 , 1  , 0 , 100 , 0 , https://www.example.com/begin
person, 50 , 10.5 , 50.0 , 0  , 5 ,   7 , 0 , https://www.example.com/api/startpoint , https://www.example.com/api/stoppoint
car   , 50 , 2.5  ,  0.5 , 0 ,  5 ,  -1 , 1 ,   , https://www.example.com/api2/stoppoint
```
Three rules.<br>
The first sends a request to `https://www.example.com/begin` when a person is detected. The person must be in the picture for at least 1 second (`Delay=1`). There is no pin activated due to the non-existing pin number 100. The person may stand still (`Move=0`).<br><br>
The second rule describes a person filling the entire image (area > 50). Say, someone at your door. The trigger set pin 7 (`Pin=7`) high (`Inv=0`) when a person is detected. The person must be in the picture for at least 1 second (`Delay=1`). At the same time, a request is sent to `https://www.example.com/api/startpoint`. Once the person leaves the scene, it will take 5 Sec (`Prolong=5`) before the reset URL is activated (`URL off=https://www.example.com/api/stoppoint`).<br><br>
The last rule will only send a request when a once-detected car leaves the scene because only the URL off is being defined (`https://www.example.com/api2/stoppoint`).<br><br>
Please note the URL addresses have no quotation marks.<br><br>
### Pin layout
![output image]( https://qengineering.eu/images/WiringPi.webp )
## COCO labels
All detectable objects:
<HTML>
<BODY TEXT="#000000">
<TABLE FRAME=VOID CELLSPACING=0 COLS=10 RULES=NONE BORDER=0>
	<COLGROUP><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86><COL WIDTH=86></COLGROUP>
	<TBODY>
		<TR>
			<TD WIDTH=86 HEIGHT=17 ALIGN=LEFT>person</TD>
			<TD WIDTH=86 ALIGN=LEFT> bicycle</TD>
			<TD WIDTH=86 ALIGN=LEFT> car</TD>
			<TD WIDTH=86 ALIGN=LEFT> motorcycle</TD>
			<TD WIDTH=86 ALIGN=LEFT> airplane</TD>
			<TD WIDTH=86 ALIGN=LEFT> bus</TD>
			<TD WIDTH=86 ALIGN=LEFT> train</TD>
			<TD WIDTH=86 ALIGN=LEFT> truck</TD>
			<TD WIDTH=86 ALIGN=LEFT> boat</TD>
			<TD WIDTH=86 ALIGN=LEFT> traffic light</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>fire hydrant</TD>
			<TD ALIGN=LEFT> stop sign</TD>
			<TD ALIGN=LEFT> parking meter</TD>
			<TD ALIGN=LEFT> bench</TD>
			<TD ALIGN=LEFT> bird</TD>
			<TD ALIGN=LEFT> cat</TD>
			<TD ALIGN=LEFT> dog</TD>
			<TD ALIGN=LEFT> horse</TD>
			<TD ALIGN=LEFT> sheep</TD>
			<TD ALIGN=LEFT> cow</TD>
		</TR>
		<TR>
			<TD HEIGHT=17 ALIGN=LEFT>elephant</TD>
			<TD ALIGN=LEFT> bear</TD>
			<TD ALIGN=LEFT> zebra</TD>
			<TD ALIGN=LEFT> giraffe</TD>
			<TD ALIGN=LEFT> backpack</TD>
			<TD ALIGN=LEFT> umbrella</TD>
			<TD ALIGN=LEFT> handbag</TD>
			<TD ALIGN=LEFT> tie</TD>
			<TD ALIGN=LEFT> suitcase</TD>
			<TD ALIGN=LEFT> frisbee</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT>skis</TD>
			<TD ALIGN=LEFT> snowboard</TD>
			<TD ALIGN=LEFT> sports ball</TD>
			<TD ALIGN=LEFT> kite</TD>
			<TD ALIGN=LEFT> baseball bat</TD>
			<TD ALIGN=LEFT> baseball glove</TD>
			<TD ALIGN=LEFT> skateboard</TD>
			<TD ALIGN=LEFT> surfboard</TD>
			<TD ALIGN=LEFT>tennis racket</TD>
			<TD ALIGN=LEFT> bottle</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> wine glass</TD>
			<TD ALIGN=LEFT> cup</TD>
			<TD ALIGN=LEFT> fork</TD>
			<TD ALIGN=LEFT> knife</TD>
			<TD ALIGN=LEFT> spoon</TD>
			<TD ALIGN=LEFT> bowl</TD>
			<TD ALIGN=LEFT> banana</TD>
			<TD ALIGN=LEFT> apple</TD>
			<TD ALIGN=LEFT>tennis racket</TD>
			<TD ALIGN=LEFT> bottle</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> broccoli</TD>
			<TD ALIGN=LEFT> carrot</TD>
			<TD ALIGN=LEFT> hot dog</TD>
			<TD ALIGN=LEFT> pizza</TD>
			<TD ALIGN=LEFT> donut</TD>
			<TD ALIGN=LEFT> cake</TD>
			<TD ALIGN=LEFT> chair</TD>
			<TD ALIGN=LEFT> couch</TD>
			<TD ALIGN=LEFT>potted plant</TD>
			<TD ALIGN=LEFT> bed</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> dining table</TD>
			<TD ALIGN=LEFT> toilet</TD>
			<TD ALIGN=LEFT> tv</TD>
			<TD ALIGN=LEFT> laptop</TD>
			<TD ALIGN=LEFT> mouse</TD>
			<TD ALIGN=LEFT> remote</TD>
			<TD ALIGN=LEFT> keyboard</TD>
			<TD ALIGN=LEFT> cell phone</TD>
			<TD ALIGN=LEFT>microwave</TD>
			<TD ALIGN=LEFT> oven</TD>
		</TR>
		<TR>
			<TD HEIGHT=18 ALIGN=LEFT> toaster</TD>
			<TD ALIGN=LEFT> sink</TD>
			<TD ALIGN=LEFT> refrigerator</TD>
			<TD ALIGN=LEFT> book</TD>
			<TD ALIGN=LEFT> clock</TD>
			<TD ALIGN=LEFT> vase</TD>
			<TD ALIGN=LEFT> scissors</TD>
			<TD ALIGN=LEFT> teddy bear</TD>
			<TD ALIGN=LEFT>hair drier</TD>
			<TD ALIGN=LEFT> toothbrush</TD>
		</TR>
	</TBODY>
</TABLE>
</BODY>

</HTML>
