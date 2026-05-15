# macro_pad
custom macropad with raspbeery pi pico and an standard config of 8 keyboard switches and an rotary encoder with button included, code is circuitpy

lib used is the adafruit_hid for circuit python 10.x 

# IMPORTANT
with the optional **"boot.py"** file in the **"CIRCUITPY"** drive you can stop the explorer from opening and **you won`t see the pi as storage device**.
to make the pi visible again you can **long press SW1 before botting the pi**, press till the pi shows up then release.

# Macropad Pinout

Encoder
- GP20 → SW (Button)
- GP21 → DT
- GP22 → CLK
- vcc → 3.3v
- gnd → gnd

Buttons
- GP10 → SW1
- GP11 → SW2
- GP12 → SW3
- GP13 → SW4
- GP14 → SW5
- GP15 → SW6
- GP16 → SW7 (extra)
- GP18 → SW8 (extra)


  
OLED
- GP4 → SDA
- GP5 → SCL
- 3.3V → VCC
- GND → GND



# Keycodes 

## Letters 
Keycode.A bis Keycode.Z

## Numbers
Keycode.ONE, TWO, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT, NINE, ZERO

## Modifier
Keycode.CONTROL, Keycode.SHIFT, Keycode.ALT, Keycode.WINDOWS
Keycode.LEFT_CONTROL, Keycode.RIGHT_CONTROL
Keycode.LEFT_SHIFT, Keycode.RIGHT_SHIFT
Keycode.LEFT_ALT, Keycode.RIGHT_ALT

## Navigation
Keycode.UP_ARROW, Keycode.DOWN_ARROW,** Keycode.LEFT_ARROW, Keycode.RIGHT_ARROW**
Keycode.HOME, Keycode.END, Keycode.PAGE_UP, Keycode.PAGE_DOWN
Keycode.INSERT,** Keycode.DELETE**, Keycode.BACKSPACE, Keycode.ENTER, Keycode.TAB
Keycode.ESCAPE, Keycode.SPACE

## funktion keys
Keycode.F1 to Keycode.F12

## Numpad
Keycode.KEYPAD_ZERO bis Keycode.KEYPAD_NINE
Keycode.KEYPAD_PLUS, Keycode.KEYPAD_MINUS
Keycode.KEYPAD_ASTERISK, Keycode.KEYPAD_FORWARD_SLASH
Keycode.KEYPAD_ENTER, Keycode.KEYPAD_PERIOD

## special symboles
Keycode.MINUS, Keycode.EQUALS, Keycode.LEFT_BRACKET, Keycode.RIGHT_BRACKET
Keycode.BACKSLASH, Keycode.SEMICOLON, Keycode.QUOTE
Keycode.GRAVE_ACCENT, Keycode.COMMA, Keycode.PERIOD, Keycode.FORWARD_SLASH
Keycode.CAPS_LOCK, Keycode.SCROLL_LOCK, Keycode.NUM_LOCK, Keycode.PRINT_SCREEN
Keycode.PAUSE

## Consumer Control (Mediabuttons, for cc.send())
**ConsumerControlCode.VOLUME_INCREMENT
ConsumerControlCode.VOLUME_DECREMENT**
**ConsumerControlCode.MUTE**
**ConsumerControlCode.PLAY_PAUSE**
ConsumerControlCode.STOP
ConsumerControlCode.SCAN_NEXT_TRACK
ConsumerControlCode.SCAN_PREVIOUS_TRACK
ConsumerControlCode.EJECT
ConsumerControlCode.FAST_FORWARD
ConsumerControlCode.REWIND
**ConsumerControlCode.BRIGHTNESS_INCREMENT
ConsumerControlCode.BRIGHTNESS_DECREMENT**

## combi examples
[Keycode.CONTROL, Keycode.C]                        # Kopieren
[Keycode.CONTROL, Keycode.V]                        # Einfügen
[Keycode.CONTROL, Keycode.Z]                        # Rückgängig
[Keycode.CONTROL, Keycode.Y]                        # Wiederholen
[Keycode.CONTROL, Keycode.S]                        # Speichern
[Keycode.CONTROL, Keycode.W]                        # Tab schließen
[Keycode.CONTROL, Keycode.T]                        # Neuer Tab
[Keycode.CONTROL, Keycode.SHIFT, Keycode.T]         # Tab wiederherstellen
[Keycode.ALT, Keycode.F4]                           # Fenster schließen
[Keycode.WINDOWS, Keycode.D]                        # Desktop anzeigen
[Keycode.WINDOWS, Keycode.L]                        # PC sperren
[Keycode.CONTROL, Keycode.ALT, Keycode.DELETE]      # Task Manager
[Keycode.ALT, Keycode.TAB]                          # App wechseln
[Keycode.WINDOWS, Keycode.LEFT_ARROW]               # Fenster links snappen
[Keycode.WINDOWS, Keycode.RIGHT_ARROW]              # Fenster rechts snappen
