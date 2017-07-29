# KSP-Autopilot Wiki
Welcome to the KSP-KRPC-AGuS-Automatic-Guidance-System wiki!

## Contents
1. Discription
2. Structure
3. Dependencies
4. Settings
    1. Settings.ini
    2. Mission.ini
5. UI
6. Creating your own Guidance Unit
7. Sequence
    1. Creating a new Sequence
    2. Creating a new Transfer
    3. Creating a new Maneuver
8. Using the Logger
9. See the Javadoc
10. Contributing

## 1. Discription

## 2. Structure
The structure is fairly simple.

First the root folder structure:

![folders.png](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/wiki/images/folders.PNG)

This project is devided in 4 main folders. 
1. The "libs" folder that contains all the external dependencies
2. The "logs" folder contains the html and txt logs generated at runtime.
3. The "settings" folder contains all the different settings and configurations of the software.
4. The "src" folder contains the main source code 

Now the "src" folder structure:

![src.png](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/wiki/images/src.PNG)

It is devied into four packages.
    1. The "formula" package contains the different formulas needed for calculating specific values
    2. The "gunit" package containes everything from the execution to the creation of a sequence
    3. The "logging" package provides a logger 
    4. The "ui" package provides different uis/guis for use with this program
## 3. Dependencies
* KSP 1.2.2
* [KRPC 0.3.8](http://forum.kerbalspaceprogram.com/index.php?/topic/62902-130-krpc-remote-procedure-call-server-v039-14th-june-2017/) and its dependencies

## 4. Settings
The "settings" folder contains all the different settings and configurations of the software.

![settings.png](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/wiki/images/settings.PNG)

In it you can find a "default" and a "missions" folder.

The "default" folder contains the default values of the basic settings and missions that get overwritten by your changes it is not recommended to change these files. 

The "missions" folder contains the different missions you want this software to execute. Missions containing of smaller missions are therefore supported. Just add more mission text files into this folder and see 4.2 Mission.ini.


### 4.1 Settings.ini
* Make sure that there always exists one document named "settings.ini" inside the "root/settings" folder. Even if it is empty.
* Make sure that there are no empty spaces following your inputs in the ini file, because they will lead to errors while reading its content. 

For more information see the [settings.ini](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/dev/settings/default/settings.ini)


### 4.2 Mission.ini
* Make sure that there always exists one document named "mission.ini" inside the "missions" folder. Even if it is empty.
* If you want to have more missions getting executed after each other just add more mission files.
* Make sure that you set the name of the next mission to follow in the ini file of the said missions.
* Make sure that there are no empty spaces following your inputs in the ini file, because they will lead to errors while reading its content. 

For more information see the [mission.ini](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/dev/settings/default/mission.ini)

## 5. UI
