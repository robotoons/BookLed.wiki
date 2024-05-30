# BookLed Console Commands

Pressing the `h` key followed by `ENTER` will display a list of commands that you can execute in the interactive console:

### SET SENSOR DISPLAY ON/OFF
`S` : Sensor display on/off 

Console command: `S`

Press `S` to show magnetic sensor real-time values. Press `S` again to stop.

### FORCE PAGE EXECUTION
`Ppp` : Force page pp, P00 = Autopage 

Console command: `Ppp` (1 ≤ pp ≤ Max Pages)

Press `Ppp` to force the execution of LED animation and audio of page pp. Press `P00` to restore automatic page execution.

### SET THRESHOLD
`Tttvvvv` : Set threshold tt to vvvv 

Console command: `Tttvvvv` (1 ≤ tt ≤ Max Pages, 0 ≤ vvvv ≤ FFFF)

This command sets a magnetic page sensor threshold.

### SET MAX PAGES
`Mmm` : Max pages to mm 

Console command: `Mmm` (1 ≤ mm ≤ FF)

This command sets the maximum number of book pages. For the book “Little Owl and the phone call” mm=0C.

### CALIBRATE PAGE
`Qpp` : Calibrate page pp 

Console command: `Qpp` (1 ≤ pp ≤ FF)

This command calibrates the magnetic sensor for a specific page. See the BookLed calibration chapter for the complete calibration procedure.

### AUTO SLEEP
`Zvvvv` : Auto sleep value, 0=disable 

Console command: `Zvvvv` (1 ≤ vvvv ≤ 9999)

This command sets the auto-sleep timer of the book. The default value of auto-sleep is 7530.

### SET ISBN NUMBER
`Ncccc` : Set ISBN number (last 4) 

Console command: `Ncccc` (1 ≤ cccc ≤ 9999)

This command sets the last 4 digits of the ISBN number of the book.

### SAVE PARAMETERS TO FLASH
`!` : Save parameters to flash 

Console command: `!`

This command stores all the parameters on non-volatile (FLASH) memory.

### SET LED COMPONENT
`Kccvv` : LED component cc (00h-17h) to level vv 

Console command: `Kccvv` (1 ≤ cc ≤ 17, 0 ≤ vv ≤ FF)

This is a command to control the luminosity of a single component of a single RGB LED.

### SET ALL LEDS TO RED
`Rrr` : All LEDs to red level rr 

Console command: `Rrr` (0 ≤ rr ≤ FF)

This is a command to control the luminosity of all the RED LEDs.

### SET ALL LEDS TO GREEN
`Ggg` : All LEDs to green level gg 

Console command: `Ggg` (0 ≤ gg ≤ FF)

This is a command to control the luminosity of all the GREEN LEDs.

### SET ALL LEDS TO BLUE
`Bbb` : All LEDs to blue level bb 

Console command: `Bbb` (0 ≤ bb ≤ FF)

This is a command to control the luminosity of all the BLUE LEDs.

### SET ALL LEDS TO WHITE
`Www` : All LEDs to white level ww 

Console command: `Www` (0 ≤ ww ≤ FF)

This is a command to control the luminosity of all the WHITE LEDs.

### SET ONE LED TO RGB VALUE
`Lllrrggbb` : LED ll (01h-08h) to rgb value rrggbb 

Console command: `Lllrrggbb` (1 ≤ ll ≤ 8, 0 ≤ rr ≤ FF, 0 ≤ gg ≤ FF, 0 ≤ bb ≤ FF)

This is a command to set the color of one RGB LED.

### PLAY SOUND
`Xss` : Play sound ss 

Console command: `Xss` (00 ≤ ss ≤ 14)

This is a command to play internal sound.

### SHOW INPUT PIN STATUS
`%` : Show input pin raw status 

Console command: `%`

This command shows the status of the input pins connected to the switch. Press `%` (ENTER) again to stop execution.

### SHUTDOWN
`O` : Shutdown 

Console command: `O`

This command shuts down the BookLed. Press the Central switch to power ON the BookLed again.

### SET GLOBAL LED INTENSITY
`Iii` : Global LED Intensity ii (hex 00h-03h) 

Console command: `Iii` (0 ≤ ii ≤ 03)

This command sets the global intensity of all the LEDs. The default value is 03.

### AUDIO ENABLE/DISABLE
`Ax` : Audio: 0=disable 1=enable 

Console command: `Ax` (0 ≤ x ≤ 1)

This command enables or disables the audio of the BookLed.

### LED ENABLE/DISABLE
`Ex` : LEDs: 0=disable 1=enable 

Console command: `Ex` (0 ≤ x ≤ 1)

This command enables or disables all the LEDs of the BookLed.

### AUTO SHOW PAGE
`Px` : Auto show page: 0=disable 1=enable 

Console command: `Px` (0 ≤ x ≤ 1)

This command enables or disables the auto show page function.

### HELP
`H` or `?` : Show help 

Console command: `H`

This command shows the console help.
