## ArduinoScript_506 API Reference

### File
- `ArduinoScript_506/ArduinoScript_506.ino`

### Purpose
Echo bytes received over serial and blink an LED connected to digital pin `5` for one second per received byte.

### Globals
- **`ledpin`**: `const int ledpin = 5;`
  - Digital I/O pin used to control the external LED

### Functions
- **`setup()`**
  - Initializes serial at 9600 baud
  - Configures `ledpin` as `OUTPUT`
  - Waits for the serial port to become available (`while (!Serial) {}`), which is primarily relevant for native USB boards (e.g., Leonardo, Micro)

- **`loop()`**
  - Checks `Serial.available()` and reads a byte when present
  - If a valid byte (>= 0) was read:
    - Writes the same byte back with `Serial.write(...)` (echo)
    - Turns the LED on, delays 1000ms, then turns it off

### Serial Protocol
- **Baud**: 9600
- **Input**: Any single byte
- **Output**: The exact same byte is sent back
- **Side effect**: LED on pin `5` is set `HIGH` for ~1000ms then set `LOW`

This simple, byte-wise protocol is useful for connectivity tests and demos. It can be extended into a command protocol (see examples below).

### Behavioral Notes
- The one-second `delay(1000)` is blocking. While the LED is on, additional incoming bytes queue in the UART buffer and will be handled after the delay.
- If there is no serial input, `loop()` returns quickly and the board remains idle.
- The `while (!Serial) {}` wait in `setup()` may block indefinitely on boards that do not enumerate as native USB serial; if using such a board and you need autostart, you can remove that line safely.

### Usage Examples

#### Arduino Serial Monitor
1. Open the Serial Monitor in the Arduino IDE.
2. Set baud to `9600`.
3. Type `A` and press send → the board echoes `A` and blinks the LED for 1s.

#### Terminal (Linux/macOS) using screen
```bash
screen /dev/ttyACM0 9600
# Type any characters; to exit: Ctrl+A, K, Y
```

#### Python (pyserial)
```python
import time
import serial

ser = serial.Serial('/dev/ttyACM0', 9600, timeout=1)
time.sleep(2)  # allow time for board reset

for ch in b"Hello":
    ser.write(bytes([ch]))
    echo = ser.read(1)
    print("sent:", bytes([ch]), "echo:", echo)

ser.close()
```

### Extending the Protocol
Add simple character commands while preserving echo behavior.

```cpp
// Example: '1' turns LED on; '0' turns LED off; others blink once
int incoming = Serial.read();
if (incoming >= 0) {
  Serial.write(incoming);
  if (incoming == '1') {
    digitalWrite(ledpin, HIGH);
  } else if (incoming == '0') {
    digitalWrite(ledpin, LOW);
  } else {
    digitalWrite(ledpin, HIGH);
    delay(1000);
    digitalWrite(ledpin, LOW);
  }
}
```

### Troubleshooting
- No echo in your terminal: Verify the correct device path and 9600 baud. On Linux, you may need to add your user to `dialout` (or `uucp`).
- LED wired incorrectly: Ensure the long leg (anode) goes through a resistor to pin `5`, and the short leg (cathode) to GND.
- Using a board without native USB (e.g., Uno): If `while (!Serial) {}` blocks startup, remove that line.

