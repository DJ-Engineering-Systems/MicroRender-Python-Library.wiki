MicroRender is a lightweight library designed for use with MicroPython or CircuitPython to simplify the process of rendering text and graphics to SSD1306 OLED displays.

The library foundation is based on the standard SSD1306 driver with improvements and custom functions added to further streamline the task of rendering and 
make it as easy as possible to create useful displays for microcontroller projects

## Getting Started

>[!IMPORTANT]
> Before you begin using MicroRender, make sure your OLED module uses the SSD1306 driver. This is commonly found on 128x64 or 128x32 displays

To begin using MicroRender in your ptoject, you must first flash it to your microcontroller. To do this, either upload **microrender.py** from the repository to the microcontroller, or create a new python file on the device called **microrender.py** and paste the code into it.

To use this in our code, we must import it:

```python
import microrender as mr
```
>[!NOTE]
>"as mr" is not requred; however is makes it much easier if you are referencing the file a lot


Since the OLED displays are I2C, we will also need to import it:

```python
from machine import I2C, Pin
```


We can then define our I2C bus:

>[!TIP]
> Many devboards have pins that they recommend using for I2C communication

```python
i2c = I2C(Pin(12), Pin(13), 10000)
```

>[!NOTE]
>Pin(12) represents your SCL Pin, set this to whatever pin you have SCL connected to. Pin(13) represents your  SDA Pin, set this to whatever pin you have SDA connected to

We can now declare our Display with our `i2c`, the screen width in pixels, and the screen height in pixels:

```python
display = mr.Oled_Display(128, 64, i2c)
```

At this point your code should look something like this:

```python
import microrender as mr
from machine import I2C, Pin

i2c = I2C(Pin(12), Pin(13), 10000)

display = mr.Oled_Display(128, 64, i2c)
```

