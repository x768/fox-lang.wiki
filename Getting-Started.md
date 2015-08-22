## Microsoft Windows

### Requirement
* Higher than Windows 7

### Download
* [fox-win64.zip](https://x768.sakura.ne.jp/fox-lang/fox-win64.zip) *RECOMMENDED*
* [fox-win32.zip](https://x768.sakura.ne.jp/fox-lang/fox-win32.zip) deprecated

## Linux (Ubuntu)

### Requirement (vm and ext-core, least)
* GCC 4 or higher
* cmake
* pcre-dev
* libgtk-3-dev
* libsqlite3-dev
* libssl-dev
* libpng*-dev
* libjpeg*-dev

### Download and Build
    $ git clone https://github.com/x768/fox-lang.git
    $ cmake -P clear-all.cmake
    $ cd src/vm/build
    $ cmake ..
    $ make
    $ cd ../..
    $ cd src/ext-core/build
    $ cmake ..
    $ make
    $ cd ../..
    $ cd src/ext-sub/build
    $ cmake ..
    $ make
    $ cd ../..
    $ cd src/ext-tk/build
    $ cmake ..
    $ make

## Mac OS X

### Requirement (Least)
* OS X 10.9 or Higher

### Download
* [fox-osx.dmg](https://x768.sakura.ne.jp/fox-lang/fox-osx.dmg)