# Description 

This section contains a gamepad that contains 4 buttons and a cross joystick. Every button has its own Arduino method and sends data when it is pressed.

**Functions**

```
bool isUpPressed()
bool isDownPressed()
bool isLeftPressed()
bool isRightPressed()
bool isAPressed()
bool isBPressed()
bool isXPressed()
bool isYPressed()

```

**Syntax**

```
myiShield.isUpPressed()
myiShield.isDownPressed()
myiShield.isLeftPressed()
myiShield.isRightPressed()
myiShield.isAPressed()
myiShield.isBPressed()
myiShield.isXPressed()
myiShield.isYPressed()
```

**Returns**

Bool value, true when is pressed.

**Parameters**

None

**Example**

```
#include <boards.h>
#include <SPI.h>
#include <RBL_nRF8001.h>
#include "iShield.h"

iShield myiShield;
	
void setup()
{
  	// Init. and start BLE library.
	ble_begin();
  	Serial.begin(9600); 
}

void loop()
{
        myiShield.getInbox();
        
            if(myiShield.isUpPressed() == true){
		Serial.println("true, Up pressed");
	}
			if(myiShield.isDownPressed() == true){
		Serial.println("true, Down pressed");
	}
			if(myiShield.isLeftPressed() == true){
		Serial.println("true, Left pressed");
	}
			if(myiShield.isRightPressed() == true){
		Serial.println("true, Right pressed");
	}
			if(myiShield.isAPressed() == true){
		Serial.println("true, A pressed");
	}
			if(myiShield.isBPressed() == true){
		Serial.println("true, B pressed");
	}
			if(myiShield.isXPressed() == true){
		Serial.println("true, X pressed");
	}
			if(myiShield.isYPressed() == true){
		Serial.println("true, Y pressed");
	}
	
}
```