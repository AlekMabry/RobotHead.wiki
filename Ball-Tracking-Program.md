This program consists of a c++ and Javascript file.

The C++ program (tracker.cpp) tracks the ball and outputs it's XY coordinates into terminal. It's code is from stache cam (github.com/jadonk/stache). The program uses color (HSV format) thresholding to only track a specific color ball. 

     * You can modify the HSV values in hsv.txt
     * By changing the number in debug.txt, you can output video and HSV values from tracker.cpp
               * 0: Regular Output
               * 1: Regular Output + Video Output
               * 2: Regular Output + Video Output + Current HSV Value Output (Through terminal).