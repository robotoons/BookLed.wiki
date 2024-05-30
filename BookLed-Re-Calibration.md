# BookLed Re-Calibration

Paper and cardboard are "living" materials. Therefore, sometimes, humidity, excessive heat, and other environmental factors can cause small deformations of the cardboard and the electronic sensor (which is not alive) can struggle and read a wrong page. But don't worry: the sensor can be easily recalibrated.

There are two re-calibration procedures: the manual procedure that works with all the FW codes and the automatic procedure that works with FW versions higher than v0.86B-T02.

## MANUAL RE-CALIBRATION PROCEDURE

1. Turn off the BookLed with the button.
2. Place it on a plane surface, a table (not metal) with the cover facing up and closed. The page on the right must be supported with the following pages.

### Calibration Commands for each page:
- q01 <enter> <enter>
- q02 <enter> <enter>
- q03 <enter> <enter>
- q04 <enter> <enter>
- q05 <enter> <enter>
- q06 <enter> <enter>
- q07 <enter> <enter>
- q08 <enter> <enter>
- q09 <enter> <enter>
- q0A <enter> <enter>
- q0B <enter> <enter>
- q0C <enter> <enter>

Issue the command `! <enter>` to save the calibration.

If all was made well, the BookLed replies with "Calibration done".

## AUTOMATIC RE-CALIBRATION PROCEDURE

This calibration procedure is applicable only in the case of FW greater than v0.86B-T02.

1. Turn off the BookLed pressing the central button.
2. Place it on the table (not metal) with the cover facing up and closed.
3. Press and hold the button until you hear seven beeps in a row. If more than ten seconds pass and it doesn't ring, it's probably not turned off or the battery is flat (in this case connect it to the computer with a mini USB cable).
4. Open the BookLed on the second page, the one with the drawings where the story begins.
5. Briefly press the button, you will hear a beep and after about two seconds a double beep.
6. After the double beep, turn the page and repeat the previous point. Pages with holes will light up blue between single beeps and double beeps.
7. After calibrating the last page, if everything went well you will hear a happy sound and the LEDs will light up green; if something has gone wrong you will hear a sad sound and the LEDs will light up red.
8. In any case the BookLed will turn off automatically at the end of the calibration.
9. If something went wrong, repeat everything from point 1.
10. If you want to interrupt the calibration, wait thirty seconds without pressing the button and the BookLed will turn off on its own.