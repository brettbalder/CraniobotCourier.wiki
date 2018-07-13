I will preface this section by stating that I am not necessarily a good programmer, given that I've taken a grand total of two classes relating to the subject. As such, I ask that more experienced programmers forgive any bad practices that I may have demonstrated in this project. I used Matlab to make the GUI because it was, at the time, the only GUI tool I knew how to use. I stuck with it given the time crunch of the semester when the project began.

There are two main files for the GUI: the CraniobotCourier.m and .fig files. The .fig file opens up the Matlab GUIDE editor (this can also be opened by typing "guide" into the command terminal in Matlab. GUIDE is a graphical means of producing Matlab GUIs, so use this to create buttons/indicators/ any front-end part of the GUI. What all of these elements do is controlled in the .m file. All functions that control/influence the GUI are located in the CraniobotCourier.m file. All external functions get a separate .m files.

## CraniobotCourier.m

This is the meat-and-potatoes of the GUI. The code is currently divided into nine sections that deal with the different parts of the GUI: Initializers, Port Connection, Console/Command Line, Jogging, Axis Controls, Menus and Program Generation, File Manager, Keyboard Shortcuts, and Auxiliary. These are somewhat visible divisions that are apparent when looking at the GUI window, with the exception of Auxiliary which is what happens "under the hood" but isn't directly tied to a GUI element.

## Important Functions
### CraniobotCourier_OpeneningFcn()

Located in the Initializers section. This is where all persistent data is stored so that it can be shared between all of the different functions. This data is stored in the "handles" struct which contains the handles to all GUI elements in addition to any custom data the user wants to append to the struct. Anything additions to the struct should be initialized here.

### connectButton_Callback()

Located in the Port Connection section. Many of the GUIs features are disabled until after the CNC connection has been opened, which happens in this function. It also sends a few communication settings to ensure proper communication between the GUI and machine.

### sendFileButton_Callback()

Located in the File Manager section. This function manages the Linemode Protocal for flow control of serial data (See the g2core wiki for more background). This function attempts to keep the controller's serial buffer mostly filled at all times without overfilling or starving it. If you notice communication issues during scripted operations like probing or milling, check here first. If too much data is sent to the controller, it may end up deleting parts of gcode strings or completely skipping lines. Future developers may need to tweak this if issues arise. 

### BytesAvailable()

Located in the Auxiliary section. Any communications from the controller back to the GUI go through this function first. Since the serial communication is set to asynchronous (in connectButton_Callback), it runs automatically in the background and shouldn't be an issue. Remove the colon after "newData = fscanf(device) line for debugging communication issues.

### interpretJson()

Located in the Auxiliary section. The GUI expects all communication to be in JSON format. When JSON formatted text is received in BytesAvailable(), it is sent here to be parsed. A simple switch-case statement allows different operations to be made given what information is being sent from the controller. See the G2core wiki to see which json objects you can expect (status reports, regular reports, gcode echo, etc.).

### statusReportJson()

Located in the Auxiliary section. Similar to interpret Json, but I separated it for ease of tracking machine parameters in real time.

### updateSkullPoints()

Located in the Auxiliary section. Any time a probe reports comes in, this function takes the data and stores it to the handles.skullPoints variable.

