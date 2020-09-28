In this quide i will tell how to install EUCSerialInterface, and start working with it. 

# Installation

There are two options how to install EUCSerialInterface.

## Arduino Library Manager

### Note: this library is not present in Arduino Library Manager for now.  It is in development, so you need to manually install it using second method.

You can install EUCSerialInterface through Arduino Library Manager. It is easy:

- Go to Arduino Library Manager using `Sketch -> Include Library -> Manage Libraries`, or ⇧⌘I and Ctrl + Shift + I on Mac and Windows respectively
- Click on the search field, and write EUCSerialInterface
- Click `Install`

Done! You have installed this library using Arduino Library Manager!

## Manual install

To install EUCSerialInterface manually, you need to do this:

- To go [Releases](https://github.com/GGorAA/EUCSerialInterface/releases) page on this repo
- Download the [latest](https://github.com/GGorAA/EUCSerialInterface/releases/tag/1.0.0-alpha1) release by clicking on release asset
- Go to `Arduino IDE -> Sketch -> Include Library -> Add .ZIP Library`
- Select downloaded release
- Click `Install`

Done! Library is installed :D

# Start

To start, first include the library:
```cpp
#include "EUCSerialInterface.h"
```

And create your EUC object:
```cpp
VeteranSherman unicycle(Serial, Serial);
```

Let's break this down in pieces and explain every part.

`VeteranSherman` means that you will us Veteran Sherman as your unicycle model. You can change it to your model. See [EUC Models](https://github.com/GGorAA/EUCSerialInterface/wiki/EUC-Models-Support-List) to learn more.