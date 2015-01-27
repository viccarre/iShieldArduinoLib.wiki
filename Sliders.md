# Description 

This section contains 5 sliders to send data between 0 and 100. Every slider sends data when its value has changed. Every slider has its own Arduino method.

**Functions**

```
short getSliderAValue()
short getSliderBValue()
short getSliderCValue()
short getSliderDValue()
short getSliderEValue()
```

**Syntax**

```
myiShield.getSliderAValue()
myiShield.getSliderBValue()
myiShield.getSliderCValue()
myiShield.getSliderDValue()
myiShield.getSliderEValue()

```

**Returns**

Short value between 0 and 100;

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
        
	Serial.print("Slider A value: ");
	Serial.println(myiShield.getSliderAValue());
	Serial.print("Slider B value: ");
	Serial.println(myiShield.getSliderBValue());
	Serial.print("Slider C value: ");
	Serial.println(myiShield.getSliderCValue());
	Serial.print("Slider D value: ");
	Serial.println(myiShield.getSliderDValue());
	Serial.print("Slider E value: ");
	Serial.println(myiShield.getSliderEValue());
	delay(200);
	
}
```