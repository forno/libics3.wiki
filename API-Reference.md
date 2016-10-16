# libics3 Reference
the namespace `ics` include all of this library.

## class ICS3
ICS3 communication interface class.

### ICS3(const char* path, ICSBaudrate baudrate = RATE115200);
this constructor setup device for ICS3 communication.
ICSBaudrate is enum on ics::ICS3. reference for [more info of ICSBaudrate](https://github.com/forno/libics3/wiki/API-Reference#enum-class-icsbaudrate).

- param:
 + path: Path of serial device.
 + baudrate: Baud rate of serial communication.
- throw:
 + std::invalid_argument: Fail path. ex) Non tty device.
 + std::runtime_error: Fail setup task. ex) Not exist device or fail set termios.

#### Usage
```c++
ics::ICS3 ics("/dev/ttyUSB0", ics::ICSBaudrate::RATE115200);
```

#### enum class ICSBaudrate

constant|value
:--|:--
RATE115200|B115200

Note: termios.h don't has B625000 and B1250000. How do I add their?

### Angle move(const ID &id, Angle angle) const;
Move a motor to angle. Return now angle of it.

- param:
 + id: id of a servo motor.
 + angle: Want position.
- return: Now angle. angle unit is the same.
- throw: std::runtime_error: Communication error.

#### Usage
```c++
ics::Angle nowPos = ics.move(ID(1), Angle::newDegree(20)); // servo(id:1) move to 20°, return angle before moving.
```

## Reference for
[ICS3.6 software manual](http://kondo-robot.com/w/wp-content/uploads/ICS3.5_3.6_SoftwareManual_2.pdf)