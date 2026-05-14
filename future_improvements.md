# Planned

- oled 
- backlight 
- layer button system to switch modes 
- lower debounce on buttons 
- long press on buttons 
- smoother encoder scroling 1 step - 2 volume instead of 2 steps - 2 volume 
- feedback leds for debugging or visual feedback 
- case an hardware v2 or v3, oled, backlight, layer system 
- Change the configuration without writing code—for example, via a config file on the CIRCUITPY drive.
- magnetig cover 
- auto standby for oled 


*- battery and bluetooth*


# Done 

- smoother encoder scroling 1 step - 2 volume instead of 2 steps - 2 volume 
with  **divisor=x** in the "encoder = rotaryio.IncrementalEncoder(board.GP21, board.GP22, divisor=2)" line you can now change between encoder sensetivity
improving the user experience alot. you can change between sensetivitys for example: divisor=2, divisor=4 or divisor=1 
