# Building Herald
---

The Herald app builds on pretty much every commercially relevant platforms. But requires configuration steps for each platform. These will be addressed as necessary in future version of the project file.

## Build Instructions Index
---
[Linux and MacOs Desktop](###Linux-and-MacOs-Desktop)

[MingW64](###Mingw64)

iOs Simulator // documentation missing

Android Simulator // documentation missing


## Platform Availability
---
| Platform             | Builds | Packaging | Priority |
|----------------------|---------|--------------|---------|
| Linux Desktop        |   ✅   |    ❓         | T1      |
| MacOs Desktop        |   ✅   |    ❓         | T1      |
| MinGW64 Windows      |   ✅*  |    ❓         | T3      |
| Android Linux x86 (Simulator)   |   ✅   |    ❓         | T2      |
| Android Linux Arm V7 |   ❌   |    ❓         | T1      |
| iOS 12.41 x86  (simulator)      |   ✅   |    ❓         | T2      |
| iOS Arm V6 ... V8-a  |   ❌   |    ❓         | T2      |

_*currently MingW builds require several dll's to be copied into the executables directory at runtime_

---
## Build Instructions
---

### Linux and MacOs Desktop
Dependencies:
* cargo, with nightly-2019-08-23
* QtCreator, with qtquick 5.13
* libsqlite3 in your path
* git

We statically link rust into QT/C++ at build time. As such you must build the library on your platform. after cloning into the directory and cd'ing into it.

```bash
cd libherald
cargo build
cargo test # for good measure
```
Open Qt creator, select the project file under herald/heraldqt/heraldqt.pro, then select the kits you wish to compile for. You should be able to modify QML and run the program as you would any other QT application.

##### Troubleshooting

Rusqlite will not compile : make sure that libsqlite is in your path! 

Symbols not found : make sure the respective library is in libherald/target/{BUILD_MODE}/

---

### MingW64
Dependencies:
* cargo, with nightly-2019-08-23, with target triple windows-pc-gnu
* QtCreator, with qtquick 5.13, and kit MingW64
* Msys2, with libsqlite3 installed
* git

We statically link rust into QT/C++ at build time. As such you must build the library on your platform. after cloning into the directory and cd'ing into it.

```bash
cd libherald
cargo build
cargo test # for good measure
```
Open Qt creator, select the project file under herald/heraldqt/heraldqt.pro, select the kit MingW64, if it is not available, use the Qt maintenance tool to install it. 

Currently The solution for building the Herald App is very rough on MingW due to lack of a very simple script to write. Follow these steps exactly. 

1. Build (do not run) the HeraldQt Executable. 
2. Copy the following files from {QT_INSTALL_DIRECTORY}/QT/5.13.0/MingW_73_64/bin into the build directory under your desired build, wherein heraldqt.exe should be. which should be named something like /build-heraldQt... and should be in the herald root directory.
    *  QtCored.dll , QTGuid.dll, QtQMLd.dll, QTNetworkd.dll, and finally libherald.dll
3. Run as normal from QTCreator

---



