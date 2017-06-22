# Prerequisites

3 IDE could be used to develop / use this project

# Visual Studio 2017

Visual Studio Community is enough, but you could use Professional or Ultimage edition

The Visual Studio project version is only used to do some unit tests without the need to have the real hardware (they are mocked). When you launch the project, you could provide some options:

- allTests to run the tests
- motorBoardPc to run only the motorBoard
- nothing to launch motor and main boards

You need the following components:

TODO

#MPLAB 8.92

This is a deprecated tool, but the simplest to install, because it includes the compiler C32 and C16 and the legacy library (peripheral\i2c.h for example), and not the Harmony Framework (very complex)

## MPLAB.X version 3.61 or above

This is an interesting tool, and the projects could be found here under /main/projectName/projectName.X
Ex : main/meca1/MECHANICAL_BOARD_32_1.X

### Install Compilers

- PIC 30 : XC32 v1.43
- PIC 32 : XC16 v1.31

### Install Legacy Lib

You need to install the legacy lib
- For PIC 30 (xc16 compiler), you need the following library available here : http://www.microchip.com/SWLibraryWeb/product.aspx?product=PIC24%20MCU%20dsPIC%20Peripheral%20Lib
- For PIC 32, you need the following library available here : TODO