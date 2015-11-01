## Welcome to the LEDMatrix wiki!

###Overview

This class aims to make using an X/Y/Z matrix of LED's in FastLED much simpler by allowing you to use X/Y to access it.  
It copes with many wiring schemes while still allowing (0,0) to be defined as any of the corners.  
It adds several mirroring and primitive line and shape drawing functions.  
The class is templated to make the X/Y calculation for different wiring methods as efficient as possible.  
The CRGB led array for FastLED is allocated within the class.  
