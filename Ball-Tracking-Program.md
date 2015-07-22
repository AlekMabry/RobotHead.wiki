This program consists of a c++ and Javascript file.

The C++ program (tracker.cpp) tracks the ball and outputs it's XY coordinates into terminal. It's code is from stache cam (github.com/jadonk/stache). The program uses color (HSV format) thresholding to only track a specific color ball. 

     * You can modify the HSV values in hsv.txt
     * To make the executable cpp file, `./tracker`, type into terminal: 
       `g++ `pkg-config --static --libs opencv` -O3 -o tracker tracker.cpp
     * By changing the number in debug.txt, you can output video and HSV values from tracker.cpp
               * 0: Regular Output
               * 1: Regular Output + Video Output
               * 2: Regular Output + Video Output + Current HSV Value Output (Through terminal).

The ServoControl.js program takes the coordinates from tracker.cpp, then controls the servos so the ball is always centered on the screen.

You need to execute both to run the program. To do so, type this into terminal: 
`./tracker | node ServoControl.js`