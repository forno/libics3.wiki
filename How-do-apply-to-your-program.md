# Method of apply
1. [Installation](#installation)
2. [Include](#include)
3. [Use](#use)
4. [Compile](#compile)

## Installation
Reference [README.md](https://github.com/forno/libics3#the-libics3)

## Include
Your program need that code onto top:

```c++
#include<ics3/ics>
```

## Use
Create ICS3 instance:

```c++
ics::ICS3 obj {"/dev/ttyUSB0", ics::ICSBaudrate::RATE115200()}
// Create ics instance to complete setting of communication
```

Get some Instance:

```c++
ics::ID id {1}; // Create servo id is 1
auto target = ics::Angle::newDegree(40); // Create angle is 40°
```

Use instances:

```c++
auto nowAngle = obj.move(id, target); // the servo(id:1) move to 40°
                                      // and return 'now' position
```

More informetion: [API Reference](https://github.com/forno/libics3/wiki/API-Reference)

## Compile
### CAPTION
You must use c++11 supported compiler.

### Hand compile
You should specify `-lics3` for compiler to find libics3.

```bash
g++ -std=c++11 -lics3 yourcode.cpp
```

### Cmake based compile
You should specify `ics3` on `TARGET_LINK_LIBRARYS` for compiler to find libic3.