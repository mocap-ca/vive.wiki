1. Download and install a compatible copy of Visual Studio Express and Qt.   It may not be the latest version of Visual Studio that you need.  At the time of writing VS2013 looks like a good option.
 - [Visual Studio Express 2013](http://www.microsoft.com/en-us/download/details.aspx?id=44914)
 - [Qt-OpenSource](http://www.qt.io/download-open-source/)
 - [Microsoft Standalone Debugging Tools for Windows (WinDbg)](http://msdn.microsoft.com/en-us/windows/hardware/hh852365) (optional)

2. (optional) Download and install vicon sdk's: 
 - [Vicon SDK](http://www.vicon.com/products/software/datastream-sdk)
 - rename Client.h to ViconStreamClient.h
 
3. (optional) Download an install naturalpoint sdk:
 - [Naturalpoint NatNet SDK](http://www.optitrack.com/downloads/developer-tools.html)

4. Download or clone git repo

6. Load repeater/MocapSocket.pro in Qt Creator

7. Edit repeater/MocapSocket.pro file with location of optional libraries, or comment out the "CONFIG +=" lines 

8. Build.


7. Build
