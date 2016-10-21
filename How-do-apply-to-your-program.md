# Method of apply
1. [Install](https://github.com/forno/libics3/wiki/How-do-apply-to-your-program#install)
2. [Include](https://github.com/forno/libics3/wiki/How-do-apply-to-your-program#include)
3. [Use](https://github.com/forno/libics3/wiki/How-do-apply-to-your-program#use)
4. [Compile](https://github.com/forno/libics3/wiki/How-do-apply-to-your-program#compile)

## Install
Reference [README.md](https://github.com/forno/libics3#the-libics3)

## Include
Your program need that code onto top:

```c++
#include<ics3/ics>
```

## Use
Create ICS3 instance:

```c++
ics::ICS3 obj {"/dev/ttyUSB0", ics::ICSBaudrate::RATE115200} // Create ics object
```

Get Some Instance:

```c++
ics::ID id {1}; // servo id is 1
ics::Angle degree {ics::Angle::newDegree(40)}; // angle of 40°
```

Use instances:

```c++
ics::Angle nowAngle = obj.move(id, degree); // the servo(id:1) move to 40° and return now position
```

More infometion: [API Reference](https://github.com/forno/libics3/wiki/API-Reference)

## Compile
### Hand compile
You should specify `-L` and `-I` options with `your/libics3/install/path` for compiler to find libics3.

```bash
g++ -Lyour/libics3/install/path/lib -Iyour/libics3/install/path/include yourcode.cpp
```

### Cmake based compile
You need to specify cmake -Dlibics3_DIR=$HOME/libics3/lib/cmake/libics3 to find libics3.

```bash
cmake .. -Dlibics3_DIR=$HOME/libics3/lib/cmake/libics3
```

Or, if you remove `-DCMAKE_INSTALL_PREFIX` on libics3 installation, you only do normal compile.