Startup Guide


1. Open MATLAB 
2. Go to the LocoD Folder
3. In the command window, type LocoD and press Enter

A window Similar to figure 1 will open.

 
* Recording 
	* Delsys
		* Setup Delsys based on the tutorial below
		* Press Recording Button
		* Choose Delsys_Trigno as the recording Device
		* Choose Wi-Fi as communication
		* Choose 2000 Hz as the sampling frequency
		* Choose the number of EMG sensors 
		* If you will have a pressure sensor, choose it and specify the channel and pressure 
threshold that marks toe off and heel contact]
		* If you have IMU in the IMU tab, choose the channels you want to record from
		* Press start recording
	* Dummy Device
		* You can choose Dummy device for occeasions that you just want to test a feature and you do not have access to a physical recording device
		* I f you choose this device you will see sine signal as recorded data
 

 
 
 
* Offline Processing
	* Press processing
	* Load Signal
	* Bad rounds if bad rounds
	* Select a subset of channels (Only if you don’t want to use all channels)
	* Choose a filter for EMG and IMU (You can choose multiple filters)
	* Data extraction amount before and after each hc and to
	* Window length
	* Window increment
	* train, test, validation percentage
	* press treat signal
	* choose features for EMG
	* choose features for IMU
	* press extract features
	* Choose the processing method 
	* Choose the classifier type 
	* Choose classifier architecture
	* choose the validation type
	* Press offline classification
* Load Signal
	* Press Load Signal
	* From menu choose load
	* Load desired signal
	* You can scroll through it and choose the amount of scrolling steps in the text box
 

Setup Delsys

	Download Trigno Control Utility and Trigno Software Development Kit (SDK) Server : https://delsys.com/downloads/INSTALLER/trignosdkserver_3-6-0.exe
	Open Trigno control utility and connect to the sensors
	Connect to Trigno
If you have the legacy version, you must press the button until they are paired. For the current version of the Trigno sensor, put the magnet close to the sensor, and it will be paired. For more information, check Delsys catalog https://delsys.com/support/documentation/#usersguide.
Recording Checklist
Insole
You need to have an indicator for the gait phase. In this case, toe-off and heel contact. You can put a pressure sensor in an insole and ask the participants to wear it. In this study, Delsys pressure sensor was used but other pressures can be integrated and synchronized with the system.
Keyboard
Seniam to find muscles
http://seniam.org/leg_location.htm

