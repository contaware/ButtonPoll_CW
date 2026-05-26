# ButtonPoll_CW

Debounce a push-button switch connected to ground (no interrupts are used).

Only a single function is necessary, that's `pressed()` which must be polled continuously in your `loop()`. The `pressed()` function will return `true` only once, exactly when your button gets pressed.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: Arduino](https://img.shields.io/badge/Platform-Arduino-00878F?logo=arduino&logoColor=white)](https://arduino.cc)

## Installation

### Arduino Library Manager (Recommended)

1. In the Arduino IDE, go to **Sketch > Include Library > Manage Libraries...**
2. Search for **ButtonPoll_CW**
3. Click **Install**

### Manual Installation

1. Download the repository as `.zip`
2. Open Arduino IDE
3. Go to **Sketch > Include Library > Add .ZIP Library...**
4. Select the downloaded file

## Usage

```cpp
#include "ButtonPoll_CW.h"

ButtonPoll_CW btn;
const byte BUTTON_PIN = 7;

void setup()
{
  // Init Serial
  Serial.begin(9600);
  
  // Init button
  btn.begin(BUTTON_PIN);
}

void loop()
{
  if (btn.pressed())
    Serial.println("Button Pressed");
}
```
