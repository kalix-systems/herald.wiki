# Building Herald
---

The Herald app builds on pretty much every commercially relevant platforms. But requires configuration steps for each platform. These will be addressed as necessary in future version of the project file.

## Build Instructions Index
---
[Linux and MacOs Desktop](###Linux-and-MacOs-Desktop)

MingW // documentation missing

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
cargo test #for good measure
```
Open Qt creator, select the project file under herald/heraldqt/heraldqt.pro, then select the kits you wish to compile for. You should be able to modify QML and run the program as you would any other QT application.

---





