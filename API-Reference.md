# API Reference
the namespace ics include all of this library.

## class ICS3
ICS3 communication interface class.

### ICS3(const char *path, Baudrate baudrate = RATE115200);
this constructor setup device for ICS3 communication.
Baudrate is enum on ics::ICS3. reference for [more info](https://github.com/forno/libics3/wiki/API-Reference#enum-baudrate).

- param:
 + path: path of serial device.
 + baudrate: baud rate of serial communication.
- throw:
 + std::invalid_argument: fail path. ex) non tty device.
 + std::runtime_error: fail setup task. ex) not exist device or fail set termios.
- Usage: ics::ICS3 ics("/dev/ttyS1", ics::ICS3::RATE115200);

#### enum Baudrate

constant|value
--------|-----
RATE115200|B115200

Note: termios.h don't has B625000 and B1250000. How do I add their?

### Angle move(const ID &id, Angle angle) const;
move a motor to angle. return now angle of it.

- param:
 + id: id of a servo motor.
 + angle: want position. you need create Angle instance before run this.
- return: now angle. angle unit is the same.
- throw: std::runtime_error: Communication error.

## Reference from
[ICS3.6 software manual](http://kondo-robot.com/w/wp-content/uploads/ICS3.5_3.6_SoftwareManual_2.pdf)