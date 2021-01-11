# Files in this repo and what to do with them


## Folders
- DataProfiles - contains data templates to interpret the log CSV file....copy to DashWare's DataProfile documents folder on your computer (not your project folder).
    - ArduPilot(4.1).xml - basic setup for Plane/Copter/Rover for logs created using the development branch firmware ("latest" in the firmware downloads page)
    - ArduPilot(pre4.1).xml -basic setup for Plane/Copter/Rover for logs created using the Stable firmware releases PRIOR to the ArduPilot 4.1 release

- Gauges - gauges created to use the above profiles...some are vehicle specific..name is pretty self-explanatory. Copy to DashWare Gauges folder, they will appear in the toolbox for project use. Both metric and imperial versions are provided, as well as Plane and Copter flight mode panels.

- Settings - where custom Data Types are stored...copy the CustomDataTypes.xml
       to DashWare's Settings folder

- Examples: An example project....Copy the folder to the Dashware Projects directory, copy the Settings and DataProfiles folders' contents over to the Dashware directory's folder. The .csv file is the datafile for a flight, with a shortened version of a flight's video available at: https://youtu.be/9KL4A4693nM since large files are difficult to manage here. Download the video from YouTube for experimenting. Open DashWare and the project folder you added...it will ask for the video and data file...use the ArduPilot data profile when asked...have fun!