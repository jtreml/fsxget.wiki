# HowTo: SimConnect Network Configuration
This HowTo article describes how to configure FSXGET to run on a PC different from the one you're running FSX on. This is for all of you who want to run FSXGET and Google Earth on one computer and FSX on another.
## Step by Step Setup Guide
_Step 0) I assume you have on computer with FSX installed and another one with Google Earth installed._

**Step 1) [Download FSXGET](http://www.codeplex.com/fsxget/Release/ProjectReleases.aspx) and install it on the same computer on which you've installed Google Earth.**

**Step 2) [Download the SimConnect Config Tool](http://www.codeplex.com/simconnectconfigtool/Release/ProjectReleases.aspx) and install it on the computer on which you've installed Flight Simulator X.**

**Step 3) Run the SimConnect Config Tool (from the Start menu) on this computer and set it up according to the images below.**

![](HowTo_SimConnect_Network_Configuration_cfgtool_01.png)

![](HowTo_SimConnect_Network_Configuration_cfgtool_02.png)
_In the address field, '0.0.0.0' is NOT a mistake. You can leave this as it is!_

![](HowTo_SimConnect_Network_Configuration_cfgtool_03.png)

**Step 4) Run FSXGET on the other computer, go to the options menu and set it up as shown below.**

![](HowTo_SimConnect_Network_Configuration_fsxget_01.png)

![](HowTo_SimConnect_Network_Configuration_fsxget_02.png)
_In the address field here, you MUST enter the address OR hostname of the computer that will run Flight Simulator X._

![](HowTo_SimConnect_Network_Configuration_fsxget_03.png)
_Exit FSXGET and restart it._

**Step 5) Done!**

## Important Notes
* **This guide has been written for FSXGET 0.1 Beta 1 and SimConnect Config Tool 1.0 Beta 1. As the version suggest, it's a beta version, there may still be bugs and problem. PLEASE TELL US ABOUT ANY PROBLEM OR BUG YOU ENCOUNTER! We can't fix what we don't know about.**
* After setting up FSXGET for remote connection to FSX, you have to restart it, that's important! Click the FSXGET tray icon, select exit and then restart the program from the Start menu.
* The SimConnect Config Tool and FSXGET both use port 9017 as default. You're of course free to select another port, just make sure you select the same port in both, FSXGET and the SimConnect Config Tool and make sure you're firewall (in case you have one) doesn't block this port.
* In the SimConnect Config Tool, the address is set to '0.0.0.0'. That's fine! You don't have to change that. Whereas in FSXGET, instead of '192.168.0.1', you'll have to enter the address OR hostname of the computer running Flight Simulator X, i.e. the computer it should connect to!
* As mentioned above, this guide is for FSXGET 0.1 Beta 1 and SimConnect Config Tool 1.0 Beta 1. It is likely to apply to future versions, too, though the screenshots above may not always be from the latest version. You may notice slight differences for future version. If there's any problem understanding this guide, let us know!

### Last But Not Least

We'll be happy about any kind of feedback. Please use the comments on this page to let us know whether this guide did work for you or not. Any suggestions, likes, dislikes, problems or bugs are welcome! This way at least we know what to change in future versions!