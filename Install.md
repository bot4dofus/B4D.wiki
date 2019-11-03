## Prerequists
### Windows
- [Download and install WinPcap](https://www.winpcap.org/)
- [Download and install Java](https://www.java.com)

### Linux
- Open a terminal
- Download and install libpcap `sudo apt-get install libpcap-dev`
- [Download and install Java](https://www.java.com)

### Mac
_If you have a mac, you can [help us](https://github.com/LucBerge/B4D/issues)._

## Installation
### Windows
- Download the [latest B4D version](https://github.com/LucBerge/B4D/releases)
- Launch B4D by double clicking on `B4D-yyyy.MM.dd.jar`

### Linux
- Download the [latest B4D version](https://github.com/LucBerge/B4D/releases)
- Download the file `libjpcap.so` and place it next to `B4D.jar`
- Open a terminal in `B4D.jar` repertory
- Make it executable `sudo chmod +x B4D.jar`
- Download the library libstdc++2.10 `sudo wget http://archive.debian.org/debian/pool/main/g/gcc-2.95/libstdc++2.10-glibc2.2_2.95.4-27_i386.deb`
- Install the library `sudo dpkg -i libstdc++2.10-glibc2.2_2.95.4-27_i386.deb`
- Launch B4D `sudo java -Djava.library.path="." -jar B4D.jar`

### Mac
_If you have a mac, you can [help us](https://github.com/LucBerge/B4D/issues)._

***

One more step before using the bot. You have to [configure it](https://github.com/LucBerge/B4D/wiki/Configure).