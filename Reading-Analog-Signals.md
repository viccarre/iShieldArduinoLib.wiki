# Description 

This section contains 6 labels to show values between 0 and 255. The main purpose of this section is to display analog signals which are read from the Arduino.

**Functions**

```
void SetSignal0(char myValue)
void SetSignal1(char myValue)
void SetSignal2(char myValue)
void SetSignal3(char myValue)
void SetSignal4(char myValue)
void SetSignal5(char myValue)

```

**Syntax**

```
myiShield.SetSignal5()
myiShield.SetSignal4()
myiShield.SetSignal3()
myiShield.SetSignal2()
myiShield.SetSignal1()
myiShield.SetSignal0()
```

**Returns**

None

**Parameters**

char value, numeric value between 0 and 255.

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
        ble_set_name("BLEShield");
}

void loop()
{
	myiShield.SetSignal5(234);
	myiShield.SetSignal4(245);
	myiShield.SetSignal3(129);
	myiShield.SetSignal2(158);
	myiShield.SetSignal1(234);
	myiShield.SetSignal0(123);

	
}
```