# KSP-Autopilot Wiki
Welcome to the KSP-AGuS-Automatic-Guidance-System wiki!

## Contents
1. Discription
2. Structure
3. Dependencies
4. Settings
    1. Settings.ini
    2. Mission.ini
5. UI
6. GuidanceUnit
    1. Execution
    2. Sequence
        1. Creating a new Sequence
        2. Creating a new Transfer
        3. Creating a new Maneuver
    3. Vessel
    4. Bodies
    5. Orbit
7. Using the Logger
8. See the Javadoc
9. Credits
10. Future plans
11. Version compatibility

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
* [NHLogJava](https://github.com/Nik4053/NHLogJava)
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
All the different uis/guis for this software are stored in the src/ui/ package.
Every different ui needs a static main(String[] args) method to be executed.
In order to setup the ui as fast as possible a SETUP class is provided.
On creation of this class it will connect to the given (settings.ini) server.
To start the programm just use the start method.
Apart from that there are not further requirements for a ui/gui.

## 6. GuidanceUnit
This is the "root/src/gunit" package.
It is the main part of this software and contains hopefully everything needed for an automatic guidance system 
### 6.1 Execution
The "execution" package contains the executive part of the program.
It is responsible for using the other parts of this software to guide the vessel to a specific location.
It is also the only part of this software that will write data and send commands back to the ksp.
All other parts are only getting data.

To create your own execution you have to implement the EXECUTION interface.
Make sure that your execution is set inside the GUIDANCEUNIT class.
You can use different assists provided in the "assists" package. They all implement the ASSISST interface.
Your execution has to run by just using the run() method.

To make your execution as clean as possible and provide an extension that everyone else can also use please use the ASSIST interface for things like special transfer. See existing classes.
Diagram:
![execution.png](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/wiki/images/execution.png)
### 6.2 Sequence

The sequence class creates a sequence in order to get from the given start orbit to the final orbit.
To do that it uses transfers and maneuvers.

In short: 
* The Sequence is a complete sequence of transfers going from the start to the destination
* The Transfer is a sequence of maneuver that make up this transfer
* A Maneuver is a single Burn in a specific direction at a specific time

Diagram:
![sequence diagramm.png](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/wiki/images/sequence.png)
#### 6.2.1 Sequence
To make a sequence just extend the SEQUENCE class in the "sequence" package.
The SEQUENCE class is the root of this package.
You can use different Transfers to get from the current orbit to a final orbit.
You can use the current SEQUENCE_NORMAL class es reference.
#### 6.2.2 Transfer
To make a transfer just extend the TRANSFER class.
A transfer consists of different maneuvers and is called by a sequence.
The purpose of a transfer is it to use these maneuvers to get to the given orbit.
But unlike the sequence a transfer is way more contained and specif and does only a small task, like a Hoohman Transfer.
#### 6.2.3 Maneuver
To make a transfer just extend the MANEUVER class.
A maneuver is called by a transfer.
A manuever consists of only a single burn in a given direction at a set universal time (ut).
To further specify the burn the VECTOR_BURN and VEXTOR_ORIENTATION classes are used.
### 6.3 Vessel
The vessel "package" provides all information about a given vessel.
Use the VESSEL class as root.
To get the krpc vessel class use the getVessel() method inside the VESSEL class.
Be careful not tom confuse this with the vessel class of krpc.
Diagram:
![vessel.png](https://github.com/Nik4053/KSP-KRPC-AGuS-Automatic-Guidance-System/blob/master/wiki/images/vessel.png)
### 6.4 Bodies
This class provied a complete map containing all bodies in the system and methods to search for a way to get from one body to another.

### 6.5 Orbit
This class is one of the most important features of this programm. Every other class in this software uses these orbits to create new maneuvers, or to execute them.
Be carefull to to confuse this with the Orbit method provided by krpc.

## 7. Logger
The logger is made out of two parts. The html logger and the txt logger.
For more information see [NHLogJava](https://github.com/Nik4053/NHLogJava)

## 8. Javadoc
 https://nik4053.github.io/KSP-AGuS-Automatic-Guidance-System/
## 9. Credits
* Niklas Heidenreich (Nik4053)
* Jakob Emmerling

## 10. Future plans
* Raspberry Pi Zero Display-O-Tron HAT integration
* inclination change
* better vessel orientation
* planetary transfers
* rover support
* landing
* docking
* ballistic transfer

## 11. Versions

    Compatible versions:
    AGuS | KRPC|  KSP
    0.8.0|1.2.8|1.2.2