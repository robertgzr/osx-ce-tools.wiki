# bootloadHID

### Build from source

0. `brew install libusb libusb-compat`
1. `git clone https://github.com/robertgzr/bootloadHID`
2. `cd commandline`
3. `make VENDORID=0x16c0 PRODUCTID=0x05DF`

### Via homebrew

Homebrew takes care of installing dependencies...

`brew install --HEAD https://raw.githubusercontent.com/robertgzr/osx-ce-tools/master/bootloadhid.rb`
