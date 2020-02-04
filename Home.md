Settings for modified bobbycar having one (or two) hoverboards as wheels and controlled by a single xbox trigger acting as gas lever.

## Settings within `Inc/config.h` file:

**Input:**
* ADC input variant is chosen via `#define VARIANT_ADC` 

**Battery calibration settings:**
* Why PWM deadtime from 48 to 32
* BAT_CALIB_REAL_VOLTAGE = 4050
* BAT_CALIB_ADC = 1533
* BAT_CELLS = 10

**Debug:**
* #define DEBUG_SERIAL_ASCII enabled if not transpotter variant is chosen.
* DEBUG_SERIAL_USART3 for ADC Input
``
