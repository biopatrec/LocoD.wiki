Startup Guide


1. Open MATLAB 
2. Go to the LocoD Folder
3. In the command window, type LocoD and press Enter

A window Similar to the figure below will open.

![](https://github.com/biopatrec/LocoD/blob/main/Images/LocoD.png)

## Recording 

!!You can also watch this video : [Recording signal with LocoD](https://github.com/biopatrec/LocoD/blob/main/Video/LocoDProcessing.mp4)

To start recording, press record.

A window similar to Figure 2 will open.

![](https://github.com/biopatrec/LocoD/blob/main/Images/AFEGUIEMG.png)

To start recording on Delsys you need to setup Delsys first
Setup Delsys

1. Download Trigno Control Utility and Trigno Software Development Kit (SDK) Server : [Delsys Software]( https://delsys.com/downloads/INSTALLER/trignosdkserver_3-6-0.exe)
	
2. Open Trigno control utility and connect to the sensors. For more information, check the[Delsys Guide](https://delsys.com/support/documentation/#usersguide.)

### Recording Checklist
#### Insole
You need to have an indicator for the gait phase. In this case, toe-off and heel contact. You can put a pressure sensor in an insole and ask the participants to wear it. In this study, Delsys pressure sensor was used, but other pressures can be integrated and synchronized with the system.
#### Keyboard
It is better to have a small keypad to enter locomotion modes.
####  Attaching Electrodes
You can use Seniam Atlas to find desired muscles.
[Seniam Atlas](http://seniam.org/leg_location.htm)


### Delsys
1. Setup Delsys based on the tutorial above and demo video
2. Press Recording Button
3. Choose Delsys_Trigno as the recording Device
4. Choose Wi-Fi as communication
5. Choose 2000 Hz as the sampling frequency
6. Choose the number of EMG sensors 
7. If you will have a pressure sensor, choose it and specify the channel and pressure threshold that marks toe off and heel contact.
8. If you have IMU in the IMU tab, choose the channels you want to record from
9. Press start recording
### Dummy Device
		* You can choose Dummy device for occasions when you just want to test a feature and you do not have access to a physical recording device
		* If you choose this device, you will see a sine signal as recorded data
 
## Offline Processing
1. Press processing
2. Load Signal from [LocoD Repository](https://zenodo.org/record/7350561#.Y4-lVXbMI7d)
3. Click remove bad rounds if you want to remove the rounds that you accidentally marked a locomotion mode by fault
4. Select a subset of channels (Only if you don’t want to use all channels)
5. Choose a filter for EMG and IMU (You can choose multiple filters). (Notch and 20-500 Hz)
6. Data extraction amount before and after each heel contact and toe off (100 milliseconds after and 200 milliseconds before each gait phase)
7. Window length (200 milliseconds)
8. Window increment (30 milliseconds)
9. train, test, validation percentage (20 percent train and 80 percent test)
10. press treat signal
11. choose features for EMG (4 Hudgins features)
12. choose features for IMU (4 common features)
13. press extract features
14. Choose the processing method (LDA)
15.  Choose the classifier type
16. Choose classifier architecture (Mode Specific phase dependent)
17. Choose the validation type (10-fold)
18. Press offline classification

## Load Signal
1. Press Load Signal
2. From menu choose load
3. Load desired signal
4. You can scroll through it and c b the amount of scrolling steps in the text box
 

