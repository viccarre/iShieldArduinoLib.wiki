# Description 

This section contains a very basic display to show the temperature and humidity from a sensor connected at the Arduino. 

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
        myiShield.getInbox();
        
	myiShield.setTemperature(15);
	myiShield.setHumidity(23);
	
}
```