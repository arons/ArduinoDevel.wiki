This project is intended to easily and fast compile and deploy an Arduino project.
It contains a base Makefile and ANT script. Both of them can be included in your project to build and deploy your project.

If your are using Eclipse, you don't need any additional plugin. Simply use the ant script. Optional you can install  "Eclipse for C/C++ Developers" if you want syntax highlighting.

It works under linux and windows.

Any suggestions or corrections would be greatly appreciated, thx.

# Dependencies
* [Arduino Software](http://arduino.cc/en/Main/Software)

# Install 
Download the project: <br>
`$ git clone git@github.com:arons/ArduinoDevel.git ArduinoDevel` <br>
or by https:<br>
`$ git clone https://github.com/arons/ArduinoDevel.git`

#Quick start
Create your project directory and create a Makefile.
Makefile example: 

    ARDUINODIR := <your arduino sdk dir>
    BOARD := uno
    SERIALDEV := /dev/ttyACM0
    
    ARDUINODEVEL := ~/workspace/ArduinoDevel
    include $(ARDUINODEVEL)/master.mk

Add your libraries under "lib" directory.
Check project examples under the `example` directory.

run `$ make help` for a list of possible action

run `$ make boards` to have a list of available board.   
NOTE: for arduino nano you need to specify the CPU as well.   
After you set the BOARD use `$ make board_info` to show the available cpu.   
