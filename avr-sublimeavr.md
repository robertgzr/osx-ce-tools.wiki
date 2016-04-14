# Sublime Text 3 with SublimeAVR

If you don't have PackageControl. [Get it here.](https://packagecontrol.io/installation)

### Install SublimeAVR

1. Open Package Control: `Preferences -> Package Control`
2. Select `Package Control: Install Package`
3. Type `AVR` into the search box and select the package to install it

### Custom SublimeAVR-Template

[This script](SublimeAVR/install_template.sh) puts the contents of the **htw** directory into the right place so you can use it as a template in SublimeAVR.

As of now this provides:
* `main.c`
* `settings.h` - use this to set `F_CPU`
* `Makefile` - if you installed `bootloadHID` with brew, you can simply do `make flash` to flash your program onto the board