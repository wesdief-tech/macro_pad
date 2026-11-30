# macro_pad

<disclaimer: some parts are writen with AI. this repository is for privat data collection and experimentation ONLY.>

custom macropad with raspbeery pi pico and an standard config of 6 keyboard switches and an rotary encoder with button included, code is circuitpy

lib used is the adafruit_hid for circuit python 10.x 

Macropad Pinout
Encoder
- GPIO 20 → SW (Button)
- GPIO 21 → DT
- GPIO 22 → CLK
- vcc → 3.3v
- gnd → gnd

Buttons
- GPIO 10 → SW1
- GPIO 11 → SW2
- GPIO 12 → SW3
- GPIO 13 → SW4                                     
- GPIO 14 → SW5                                  
- GPIO 15 → SW6                                    
- GPIO 16 → SW7 (extra) 
- GPIO 17 → SW8 (extra)

 [sw1] [sw6]    [enc]  -  [GPIO 10] [GPIO 13]  [GPIO 20]
[sw2] [sw5]            -  [GPIO 11] [GPIO 14]
[sw3] [sw4] [sw7][sw8] -  [GPIO 12] [GPIO 15]  [GPIO 16] [GPIO 17]
  
OLED
- GPIO 4 → SDA
- GPIO 5 → SCL
- 3.3V → VCC
- GND → GND



# Keycode Referenz

## Buchstaben
Keycode.A bis Keycode.Z

## Zahlen
Keycode.ONE, TWO, THREE, FOUR, FIVE, SIX, SEVEN, EIGHT, NINE, ZERO

## Modifier
Keycode.CONTROL, Keycode.SHIFT, Keycode.ALT, Keycode.WINDOWS
Keycode.LEFT_CONTROL, Keycode.RIGHT_CONTROL
Keycode.LEFT_SHIFT, Keycode.RIGHT_SHIFT
Keycode.LEFT_ALT, Keycode.RIGHT_ALT

## Navigation
Keycode.UP_ARROW, Keycode.DOWN_ARROW, Keycode.LEFT_ARROW, Keycode.RIGHT_ARROW
Keycode.HOME, Keycode.END, Keycode.PAGE_UP, Keycode.PAGE_DOWN
Keycode.INSERT, Keycode.DELETE, Keycode.BACKSPACE, Keycode.ENTER, Keycode.TAB
Keycode.ESCAPE, Keycode.SPACE

## Funktionstasten
Keycode.F1 bis Keycode.F12

## Numpad
Keycode.KEYPAD_ZERO bis Keycode.KEYPAD_NINE
Keycode.KEYPAD_PLUS, Keycode.KEYPAD_MINUS
Keycode.KEYPAD_ASTERISK, Keycode.KEYPAD_FORWARD_SLASH
Keycode.KEYPAD_ENTER, Keycode.KEYPAD_PERIOD

## Sonderzeichen
Keycode.MINUS, Keycode.EQUALS, Keycode.LEFT_BRACKET, Keycode.RIGHT_BRACKET
Keycode.BACKSLASH, Keycode.SEMICOLON, Keycode.QUOTE
Keycode.GRAVE_ACCENT, Keycode.COMMA, Keycode.PERIOD, Keycode.FORWARD_SLASH
Keycode.CAPS_LOCK, Keycode.SCROLL_LOCK, Keycode.NUM_LOCK, Keycode.PRINT_SCREEN
Keycode.PAUSE

## Consumer Control (Medientasten, für cc.send())
ConsumerControlCode.VOLUME_INCREMENT
ConsumerControlCode.VOLUME_DECREMENT
ConsumerControlCode.MUTE
ConsumerControlCode.PLAY_PAUSE
ConsumerControlCode.STOP
ConsumerControlCode.SCAN_NEXT_TRACK
ConsumerControlCode.SCAN_PREVIOUS_TRACK
ConsumerControlCode.EJECT
ConsumerControlCode.FAST_FORWARD
ConsumerControlCode.REWIND
ConsumerControlCode.BRIGHTNESS_INCREMENT
ConsumerControlCode.BRIGHTNESS_DECREMENT

## Kombis Beispiele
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
