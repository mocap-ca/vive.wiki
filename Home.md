![Oculus Rift Motion Capture](http://mocap.ca/vive/images/oculus2.jpg)

VIVE - Very Immersive Virtual Experience
Vive, La Revolution

This project was started in 2014 by Alastair Macleod at Emily Carr University.

The initial goal was to see if using passive optical motion capture to track an Oculus Rift could be used to create an immersive experience.  This objective was achieved.  The physical Oculus Rift is motion captured and in realtime with low latency the data is piped to unity to drive the virtual Oculus Rift.  The output is wirelessly transmitted to the device.  This results in an untethered virtual experience, which can include hands, feed or even a full body avatar.

The future goals for this project is:

 - Develop opensource tools to create an immersive virtual experience
 - Develop or adopt tools and protocols to allow virtual spaces to overlap
 - Using observation and experimentation; explore new user experiences, interactivity and UI/UX language and protocols



The system comprises of the following components:
 - Repeater Application - capture and distribute data 
 - Unity Player - r

The initial system was built using the following hardware and software:
 - 40 Camera Vicon Motion Capture for realtime mocap
 - Custom data translation code to facilitate communication between Vicon and Unity
 - Unity Pro for realtime rendering
 - Autodesk Maya for scene creation
 - Dell workstations and NVidia Graphics Cards for data processing and rendering
 - Paralinx Arrow for wireless HDMI (untethered operator) 

The system has been extended to support:
 - Naturalpoint (Motive) capture system
