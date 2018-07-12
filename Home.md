![BattletechModder Mercs Logo](https://github.com/gcurrier/BattletechModder/blob/master/resources/Battletech-Mercs-Logo.png)

# BattletechModder wiki

## Summary 
Current version is 0.3.4a

## Changelog
|Commit Date|Details|
|:---------------|:----------|
|**2018.06.01 23:30**|Updated Menubar to add functionality to menu items|
||Updated Tabs to add labels (temporary - code testing only)|
||Added imagery for installer, app window titlebar and shortcut icon|
||Rebuilt and pushed changes (version 0.2a - "a" is for Alpha, e.g dev testing)|
|**2018.06.02 23:39**|Added display of selected directory path and associated sub-folder|
||Updated [README](https://github.com/gcurrier/BattletechModder/blob/master/README.md)|
|**2018.06.07 00:47**| Changed path display method Listener. Listener was activated upon view instantiation. It is now activated during the _controller_ instantiation instead. Also removed OnSelectionChanged methods from being called within the fxml - (was effectively firing the tab display methods twice upon selection).|
|**2018.06.09 10:00**|Added code for instantiation of TreeView in tab display|
||Added ability for application to read and parse all files associated with selected tab|
|**2018.06.14 21:11:00**| Fixed build.xml (wasn't including external libraries)|
|**2018.07.01 22:33:00**| Updated Table data displays |
|**2018.07.12 22:40:00**| Added button click functionality in table display pane of each tab.|
||Cleaned up old code and comments.|

_The current build (0.3.4a) adds edit and save button functionality. Clicking on the Edit button allows you to edit the "Details" field in the displayed table. Clicking the Save button will, in the future, make a copy of the original file and save it to a backup folder containing the data of the backup in the foldername, as well as save the newly edited data back into a file in the originating folder._

## Installation

### For those of you feeling "hands-on", the .jar file is also included: 
 
- [Click Here](https://github.com/gcurrier/BattletechModder/raw/dev/build/dist/BattletechModder.jar) _to download the "nightly" build with newest additions (generally the latest build after I get tired of working on it for the day)_.
- [Click Here](https://github.com/gcurrier/BattletechModder/raw/dev/build/dist/BattletechModder.jar) _to download the last, most stable build for release and user testing/criticism (weekly, at the latest)_.

![Execute Jar Example](https://github.com/gcurrier/BattletechModder/blob/master/blob/master/resources/runJarfile.PNG)

(You will need java version 1.8.0_172 installed to run it). 

Open a command prompt or Powershell window and...
```
java -jar BattletechModder.jar
```

### Otherwise, to install the .exe:

[Click Here](https://www.dropbox.com/s/4xy28a3mdjlwahd/BattletechModder-0.3.4a.exe?dl=0) to download from DropBox

_The application is not signed with a certificate, so you may have to allow your anti-virus to run it._

_Also, there are no pop ups or spyware here (I'm really not interested in anyone else's computer information flotsam, nor am I interested in doing someone else's advertising for them)._

_In either case, as with everything else you download, **use at your own risk** - I am not responsible for you not taking the proper precautions or not making backups of files you decide to change BEFORE you change them._

### Install Location
The app installs (on windows) to _C:\Users\userName\AppData\Local\BattletechModder_. There, you will find the BattletechModder.exe file, for which a shortcut may be made and placed on the desktop.

![Run .exe Example](https://github.com/gcurrier/BattletechModder/blob/master/blob/master/resources/pathToExecutable.PNG)
