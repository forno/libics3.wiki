# class ICS3
The interface class of ICS3 communication.

## constructor
- ICS3(cont char* path, Baudrate baudrate = RATE115200())

### ICS3(const char* path, Baudrate baudrate = RATE115200())
this constructor setup device for ICS3 communication.

- param:
 + path: Path of serial device.
 + baudrate: Baud rate of serial communication.
- throw:
 + std::invalid_argument: Fail path. ex) Non tty device.
 + std::runtime_error: Fail setup task. ex) Not exist device or fail set termios.

#### Usage
```c++
ics::ICS3 ics("/dev/ttyUSB0", ics::ICSBaudrate::RATE115200()); // open ics3 communication
```

After sample have `ics` without declaration. that mean ICS3 instance.

## methods

- Angle move(const ID &id, Angle angle) const

### Angle move(const ID &id, Angle angle) const
Move a motor to angle. Return now angle of it.

- param:
 + id: id of a servo motor.
 + angle: Want position.
- return: Now angle. angle unit is the same(param:angle).
- throw: std::runtime_error: Communication error.

#### Usage
```c++
ID servoId {1};
Angle degree = Angle::newDegree(20);
ics::Angle nowPos = ics.move(servoId, degree); // servo(id:1) move to 20°,
                                               // return angle before moving.
```