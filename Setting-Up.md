In order to use the class you must have the following header files included in your program:-

`    #include <FastLED.h>`  
`    #include <LEDMatrix.h>`

You must declare an instance of the cLEDMatrix class as this is used to declare and modify the LED data according to the matrix dimensions, layout and origin.
Personally I use defines to make this clearer in the code, such as:-

`#define MATRIX_WIDTH   68`  
`#define MATRIX_HEIGHT  7`  
`#define MATRIX_TYPE    HORIZONTAL_ZIGZAG_MATRIX`  
`cLEDMatrix<MATRIX_WIDTH, MATRIX_HEIGHT, MATRIX_TYPE> leds;`  

You can get the memory address and size of the led array for the "addLeds" call as follows:-

`FastLED.addLeds<CHIPSET, LED_PIN, COLOR_ORDER>(leds[0], leds.Size());`  

There are four matrix types defined at the top of the LEDMatrix header file `HORIZONTAL_MATRIX`,`VERTICAL_MATRIX`,`HORIZONTAL_ZIGZAG_MATRIX`,`VERTICAL_ZIGZAG_MATRIX`.  
The type refers to led wiring order and direction. It is also possible to reverse the X and/or Y axis by using a negative (-) sign before the width/height values:-

`cLEDMatrix<MATRIX_WIDTH, -MATRIX_HEIGHT, MATRIX_TYPE> leds;`  

In the above example this would move the Y0 to the opposite end, so would be used where the first led is at the top but you still want Y0 to be at the bottom.

