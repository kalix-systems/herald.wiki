# Building Herald
---

The Herald app builds on pretty much every commercially relevant platform, but currently requires additional configuration for some platforms. This will be addressed as necessary in future versions of the project.

## Build Instruction Index
---
[Linux and MacOS](###Linux-and-MacOS)

[MinGW64](###Mingw64)

[iOS Simulator](###iOS-simulator) 

[Android](###Android)

## Deployment Instruction Index

Meson deployment for desktop \\ TBD

## Platform Availability
---
| Platform                      | Builds    | Packaging      | Priority  |
| ------------------------------| --------- | -------------- | --------- |
| Linux Desktop                 | ✅        | ❓             | T1        |
| MacOS Desktop                 | ✅        | ❓             | T1        |
| MinGW64 Windows               | ✅*       | ❓             | T3        |
| Android Linux x86 (Simulator) | ✅        | ❓             | T2        |
| Android Linux Arm V7          | ✅        | ❓             | T1        |
| iOS 12.41 x86  (simulator)    | ✅        | ❓             | T2        |
| iOS Arm64 (6s and later)**    | ✅        | ❓             | T2        |

_*currently MinGW builds require several dll's to be copied into the executables directory at runtime_

_**due to qt's technical limitations with LTS, we will not support `vintage` apple devices, no matter how much we want to_

---
## Build Instructions
---

### Linux and MacOS
Dependencies:
* cargo, with nightly-2019-08-23
* QtCreator, with QtQuick 5.13 or later
* libsqlite3 in your path
* git

We statically link rust portions of the project into Qt/C++ at build time, as such you must build the library on your platform. After cloning into the directory and cd'ing into it.

```bash
cd libherald
cargo build
cargo test # for good measure
```
Open Qt creator, select the project file under herald/heraldqt/heraldqt.pro, then select the kits you wish to compile for. You should be able to modify QML and run the program as you would any other Qt application.

##### Troubleshooting

`rusqlite` will not compile : make sure that libsqlite is in your path! 

Symbols not found : make sure the respective library is in libherald/target/{BUILD_MODE}/

---

### MinGW64
Dependencies:
* cargo, with nightly-2019-08-23, with target triple windows-pc-gnu
* QtCreator, with QtQuick 5.13, and kit MinGW64
* Msys2, with libsqlite3 installed
* git

We statically link rust into Qt/C++ at build time, as such you must build the library on your platform. After cloning into the directory and cd'ing into it.

```bash
cd libherald
cargo build
cargo test # for good measure
```
Open QtCreator, select the project file under herald/heraldqt/heraldqt.pro, select the kit MinGW64, if it is not available, use the Qt maintenance tool to install it. 

Currently The solution for building the Herald App is very rough on MinGW due to lack of a very simple script to write. Follow these steps exactly. 

1. Build (do not run) the HeraldQt Executable. 
2. Copy the following files from {Qt_INSTALL_DIRECTORY}/Qt/5.13.0/MinGW_73_64/bin into the build directory under your desired build, wherein heraldqt.exe should be. which should be named something like /build-heraldQt... and should be in the herald root directory.
    *  QtCored.dll , QtGuid.dll, QtQMLd.dll, QtNetworkd.dll, and finally libherald.dll
3. Run as normal from QtCreator

---
### iOS simulator
Dependencies:
* cargo, with nightly-2019-08-23, with target triple aarch64-apple-ios
* QtCreator, with QtQuick 5.13, and kit iOS simulator
* libsqlite3 installed and in your path
* (cargo-lipo)[https://github.com/TimNN/cargo-lipo]

if you do not already have cargo lipo, you can install it with

```bash
cargo install cargo-lipo

```
### steps

1. use cargo lipo to build the fat static-lib, to do this run

```bash
cargo lipo
```
from within the libherald directory.

2. open path/to/herald/client/heraldqtMobile/heraldqtMobile.pro in qt creator
3. Select the iOS simulator kit, and run.

### Android
---
Dependencies:
- the android SDK and NDK, which can be downloaded from android studio.
- the android toolchain for your target triple, x86_64-linux-android for simulator, or armv7_linux-androideabi for deployement, these can be installed through the standalone toolchain installation script included with the android NDK.
- the rustc toolchains for your target triple. which can be install with
```bash
rustup toolchain add x86_64-linux-android, armv7-a_linux-androideabi
```
environment:
- Android SDK in your PATH variable
- Android NDK and standalone toolchains in your path variable
- ANDROID_NDK_PLATFORM set to android-28
- ANDROID_API_VERSION set to 28
- JDK in your path, and visible by QT Creator

1. make sure Qt Creator recognizes your android deployment kits, upon opening /herald/client/mobile/heraldqtMobile.pro
you should be able to select the appropriate kit for your deployment story.
2. Compile libherald for your target triple , likely with
```bash
cargo build --target=armv7_linux-androideabi
```
3. run from qt creator.

trouble shooting step 2: 
LibSodium and Rusqlite often choose the wrong toolchains for compiling the underlying C code if your ANDROID_API_VERSION and ANDROID_NDK_PLATFORM are not set correctly. Rusqlite may require you to alias the executables <target_triple<api_number>-clang and <target_triple<api_number>-clang++ as 
<target_triple>-clang and clang++, without the respective api number. We recognize this is not great, and are putting together some environment helpers to make this build more portable.

as of 10/18/19 herald mobile does not deploy on the simulator set up by qt creator by default, but deploys on other simulators and actual android devices.
 







