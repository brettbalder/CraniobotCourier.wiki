Since every machine is different, g2core must be configured to your individual machine. This includes settings (motor mapping, status reports, input functions, etc). All of these general settings are located in the G2 folder provided in "settings_Craniobot.h". The file is currently configured for the 500mm travel [X-Carve](https://www.inventables.com/technologies/x-carve). This should be the only file you will need to alter if all you are doing is tweaking simple parameters.

### Altering Pinout

Changing the pinout of Craniobot (which runs on an Arduino Due) requires a a few more changes (NOTE: g2core v0.99 only has digital inputs). To begin, open "CranioShield-pinout.h".
1. At the top is a series of lines like ``#define INPUT1_AVAILABLE 1 ``. Define the inputs you need as "1" and those you do not as "0".
2. Add the input/output pin declarations and number assignments in CranioShield-pinout.h. The rest of the lines follow the shape ``pin_number kInput1_PinNumber = 14;``. The "kInput1_PinNumber" specifies the function of the pin and the number, "14" in this case, specifies the pin on the Due that this function is mapped to. So this example states that Due pin 14 will be "digital input 1" , or DI1 in "settings_Craniobot.h". It follows the numbering scheme printed on the Due with the exception that the Analog pins are tacked on to the end (so A0 is pin 54, A1 is pin 55, all the way to 69).
3. In gpio.h, change lines 36-40 to suit the pins you need/want
4. In gpio.cpp, add any and all pin declarations and initializations necessary. Ex, for adding inputs I added ``ioDigitalInputExt<kInput16_PinNumber , 16> _din16;`` at line 220 as well as ``_din16.reset();`` at line 400.
5. In config_app.cpp, update the table with any and all relevant changes that you have made. 
	Ex (line 425):

	``#if (D_IN_CHANNELS >= 16)
    { "di16","di16mo",_fip, 0, io_print_mo, get_int8,io_set_mo, &d_in[15].mode,     DI16_MODE },
    { "di16","di16ac",_fip, 0, io_print_ac, get_ui8, io_set_ac, &d_in[15].action,   DI16_ACTION },
    { "di16","di16fn",_fip, 0, io_print_fn, get_ui8, io_set_fn, &d_in[15].function, DI16_FUNCTION },
#endif``

	Ex (line 1144):

	``#if (D_IN_CHANNELS > 15)
   	 { "","di16", _f0, 0, tx_print_nul, get_grp, set_grp,&cs.null,0 },
	#endif``



### Developer Notes

In order to make this custom Xcode "Scheme" for the Craniobot, I had to alter a few files. First, I went to "boards.mk" and added:

``ifeq ("$(CONFIG)","Craniobot")
    ifeq ("$(BOARD)","NONE")
        BOARD=CranioShield
    endif
    SETTINGS_FILE="settings_Craniobot.h"
endif``

Second, I went to the "ArduinoDue.mk" filed and added:

``ifeq ("$(BOARD)","CranioShield)
    BASE_BOARD = g2core-due
    DEVICE_DEFINES += MOTATE_BOARD="CranioShield"
    DEVICE_DEFINES += SETTINGS_FILE=${SETTINGS_FILE}
endif``

Then, in the G2 Craniobot Target Scheme, the arguments are:

``$(ACTION) VERBOSE=1 COLOR=0 OPTIMIZATION=s CONFIG=Craniobot BOARD=CranioShield``

If the version of g2core is ever updated (current version is Firmware Build 100.26), then the files Config_app.cpp, gpio.h, gpio.cpp, boards.mk, and ArduinoDue.mk will need to be replaced with those from this repository. settings_Craniobot.h and CranioShield-pinout.h will need to be added. Lastly, the Xcode "Craniobot" Scheme will need to be made again so that everything compiles as intended.