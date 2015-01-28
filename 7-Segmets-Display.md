# Description 

This section contains a vitual 7 Segments Display so you can display numbers on it.

**Functions**

```
void setTemperature(int temp)
void setHumidity(int hum)

```

**Syntax**

```
myiShield.setTemperature(int temp)
myiShield.setHumidity(int hum)

```

**Returns**

None

**Parameters**

Int value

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
        ¡
	    myiShield.SevenSegmentsSetChar('1');
 	delay(1000);
	    myiShield.SevenSegmentsSetChar('2');
	delay(1000);
            myiShield.SevenSegmentsSetChar('3');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('4');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('5');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('6');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('7');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('8');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('9');
	delay(1000);
	    myiShield.SevenSegmentsSetChar('0');
 	delay(1000);
	
}
```