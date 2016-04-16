### via homebrew

*You need to have [homebrew](http://brew.sh/) installed on your system!*

```shell
    ## tap the repository:
    $ brew tap osx-cross/avr

    ## install latest avr-gcc:
    $ brew install avr-libc
```

This will pull the dependencies `avr-binutils` and `avr-gcc`.

For previous versions of `avr-libc` refer to [these instructions](https://github.com/osx-cross/homebrew-avr).

**This can take a while as it will build the compiler from source.**

### via Arduino IDE

The `Arduino.app` includes all `avr-*` binaries needed to compile our projects.

`/path/to/Arduino.app/Contents/Java/hardware/tools/avr/`

*if you have the official Arduino IDE from arduino.cc installed on your system you could also use the avr-compiler that is included there*

### CrossPack for AVR®

"[CrossPack](https://www.obdev.at/products/crosspack/index.html) is a development environment for Atmel’s AVR® microcontrollers running on Apple’s Mac OS X, similar to AVR Studio on Windows."