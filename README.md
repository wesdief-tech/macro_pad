# macro_pad
custom macropad with raspbeery pi pico and an standard config of 6 keyboard switches and an rotary encoder with button included, code is circuitpy

lib used is the adafruit_hid for circuit python 10.x 

Macropad Pinout
Encoder
- GP10 → CLK
- GP11 → DT
- GP12 → SW (Button)
- vcc → 3.3v
- gnd → gnd

Buttons
- GP13 → SW1
- GP14 → SW2
- GP15 → SW3
- GP16 → SW4
- GP17 → SW5
- GP18 → SW6
  
OLED
- GP4 → SDA
- GP5 → SCL
- 3.3V → VCC
- GND → GND
