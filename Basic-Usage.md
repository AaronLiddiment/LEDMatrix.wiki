# Setting Up

In order to use the class you must have the following header files included in your program:-

`    #include <FastLED.h>`  
`    #include <LEDMatrix.h>`

You must declare an instance of the cLEDMatrix class as this is used to modify the
LED data according to the matrix dimensions and layout. Personally I use defines to
make this clearer in the code, such as:-

`    #define MATRIX_WIDTH   68`
    `#define MATRIX_HEIGHT  7`
    `#define MATRIX_TYPE    HORIZONTAL_ZIGZAG_MATRIX`
    `cLEDMatrix<MATRIX_WIDTH, MATRIX_HEIGHT, MATRIX_TYPE> leds;`

There are four matrix types which are delcared at the top of the LEDMatrix header file.
HORIZONTAL_MATRIX, VERTICAL_MATRIX, HORIZONTAL_ZIGZAG_MATRIX and VERTICAL_ZIGZAG_MATRIX.
If your wired origin is not in the corner that you would like as (0, 0) you can make the
appropriate dimension negative to reverse that axis.
The LED array is allocated in the matrix class but the address of the array can be obtained by
using '[0]' after the matrix variable name and '.Size()' to obtain the number of LED's:-

`FastLED.addLeds<CHIPSET, LED_PIN, COLOR_ORDER>(leds[0], leds.Size());`

