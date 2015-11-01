To get access to the appropriate led using X and Y  

`leds(X, Y) = CHSV(255, 255, 255);`

or if you wish to just use an index, from 0 up to (number leds - 1)

`leds(i) = CRGB::Red;`

In both cases, if you specify an X/Y or index beyond the size of the matrix you will still have a valid CRGB returned but it will be the same one defined in the class as "OutOfBounds".

