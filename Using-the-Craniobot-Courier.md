###   Opening the GUI
To start the GUI, open "CraniobotCourier.m" in Matlab and press "Run"

### Connecting to the Craniobot
Insert the Craniobot's USB into the computer. In the "Connection" panel, click the "Refresh" button. Then select the port connected to the Craniobot in the "Port" menu. Lastly, click the "Open" button. If the connection was established correctly, the "Machine State" in the "System Report" panel should switch to say "READY". If the an error is thrown stating that the serial port is busy, simply press connect again. If it still doesn't connect, reboot the Craniobot by unplugging and replugging the USB cable.

### Sending Gcode Manually
The Command line in the middle of the display allows the user to send text strings directly to the Craniobot. The up- and down-arrows can be used to recall previously sent command line strings for ease of operation.

### Jogging
The "Jogging" panel in the top-right of the display allows the user to select the units of movement (inches or millimeters) of the machine by using the radio buttons, step size (how many units to move per button click) by using the text box, and direction of movement by clicking one of the 12 buttons.

### HotKeys
For ease of use, hotkeys are available. By default, the jogging buttons are mapped to the arrow keys: shift+left/right simulates the X+ or X- buttons, shift+up/down simulates the Y+ or Y- buttons, and shift+ctrl+up/down simulates the Z+ or Z- buttons. Additional hotkeys can be programmed into the GUI in the "Keyboard Shortcuts" section

### Command Commands
The "Command Commands" panel works much like the Jogging buttons. "Set Origin" will set the current position of the machine as the machine's origin in coordinate system G54, regardless of where it actually is with regards to its range of motion. G54 is the default coordinate system and is usually used as a persistent machine coordinate system (a copy of G53, refer to the G2 wiki as to why this is). "Move to Origin" simply makes a linear move to the set origin of the current coordinate system. "Home All Axes" will perform a homing routine which moves each axis of the machine to its limit of motion (set in Craniobot_settings.h in the G2 folder). The "Reset Axis" buttons will set the corresponding axis to its origin (like Set Origin, but for only the one axis). "Clear Alarm" is used to disable an alarm that gets tripped during operation (soft/hard limit hit, etc). "Reset Machine" sends a hard reset (ctrl-x) to the controller (only works for TinyG). The "Set G55 and G56" buttons are used to quickly set a coordinate system with a Z-offset from the G54 coordinate system. This may be useful for tool changing operations.

### File Manager
The "File Manager" panel allows pre-made gcode files to be streamed to the Craniobot. First, click on the "Choose File" and select a desired file on your computer to stream. Then click "Send File". The file manager follows Line Mode Protocol (see g2 wiki) which keeps the Due's planner partially filled at all times for optimal path planning. The file may be paused or aborted at any time by pressing the "Pause" and "Abort" buttons. The progress of a file being streamed is displayed next to these buttons.

### Probing Menu
The Probing Menu allows the user to programmatically create a gcode file to send to the Craniobot. For a circle, select "Probe Circle". This opens a window where the user enters the desired size location of circle (in stereotaxic coordinates) that is to be probed on a surface. The output file is saved to the same directory as CraniobotCourier.m with the name "probePath.txt".

Other probing shapes can be accessed using the "Probe Window" function. The predefined probing coordinates (located in pointGen.m) are used to generate the gcode file. By entering the "max steps" variable, the user can control the maximum distance between any two probed points. For clarification, the probing shape is then displayed in a window to the user. The output file is saved to the same directory as CraniobotCourier.m with the name "probePath.txt".

If the Craniobot has probed a surface, the coordinates of each probing are stored for as long as the the GUI is open. To probe a new surface, press the "Clear Points #" button and then continue probing as usual. TO manually edit probed points (ex probe misfire in middle of operation), you can click "Edit Points #" to pull up the probed points structure and change any value, which will be automatically saved.

### Milling Menu
Once a surface has been probed, the GUI can programmatically create a gcode tool path. First, click the "Mill Probed Points" button. In the window that opens, enter values for "Depth per pass" (how deep to mill every pass), "Skull Thickness" (the maximum depth you wish to mill), "Feedrate" (speed of all cutting movements). The output file is saved to the same directory as CraniobotCourier.m with the name "millingPath.txt".

### Tool Table Menu
The different tools that will be used by the Craniobot can be stored in "toolTable.csv". In the GUI, Open the Tool Table Menu to see the current tool listings. Tools can be altered and added by entering new descriptions and offset values. All changes are saved immediately. NOTE: This is under development/unused as of this writting.