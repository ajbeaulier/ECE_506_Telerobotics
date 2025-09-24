## ArduinoScript_506 — Serial Echo + LED Blink

### Overview
This repository contains a single Arduino sketch that reads incoming serial bytes, immediately echoes them back, and blinks an LED connected to pin `5` for one second on every received byte.

### Hardware
- **Board**: Arduino Uno (or compatible)
- **LED**: Connected to digital pin `5` through an appropriate current-limiting resistor
- **USB cable**: For uploading and serial communication

### Prerequisites
- **Arduino IDE** installed. See the official install guide: [Install the Arduino IDE](https://docs.arduino.cc/software/ide/)
- Correct board package/drivers installed for your device

### Quick Start
1. Open `ArduinoScript_506/ArduinoScript_506.ino` in Arduino IDE.
2. Select your board and the correct serial port (Tools → Board / Port).
3. Click Upload.
4. Open the Serial Monitor (or Serial Plotter) at **9600 baud**.
5. Type any character and press send. The board will echo the same byte and blink the LED on pin `5` for one second.

### Command-line Usage (Linux/macOS)
Replace `/dev/ttyACM0` with your device path (e.g., `/dev/ttyUSB0`, `/dev/cu.usbmodemXXXX`).

```bash
# Install screen if needed, then connect at 9600 baud
screen /dev/ttyACM0 9600

# Type characters; the device echoes them back and blinks the LED.
# To exit screen: press Ctrl+A, then K, then Y.
```

### API and Behavior
- **Baud rate**: 9600
- **Input**: Any byte received on the serial port
- **Output**: The exact same byte is written back over serial
- **Side effect**: LED on pin `5` turns on for ~1s, then off

See the detailed API reference: `docs/ArduinoScript_506.md`.

### Extending the Sketch
Below is a minimal example showing how to add simple commands without changing the overall structure. For instance, toggle the LED with specific characters and preserve echo behavior.

```cpp
// Example extension inside loop():
if (Serial.available() > 0) {
  int incoming = Serial.read();
  if (incoming >= 0) {
    Serial.write(incoming); // keep echo behavior

    if (incoming == '1') {
      digitalWrite(5, HIGH);
    } else if (incoming == '0') {
      digitalWrite(5, LOW);
    } else {
      // default behavior: blink once
      digitalWrite(5, HIGH);
      delay(1000);
      digitalWrite(5, LOW);
    }
  }
}
```

### Troubleshooting
- **No output in Serial Monitor**: Confirm baud is set to 9600 and the correct port is selected.
- **Permission denied (Linux)**: Add your user to the `dialout` (or `uucp`) group and re-login: `sudo usermod -aG dialout "$USER"`.
- **LED not blinking**: Verify LED is on pin `5` with proper resistor. Some boards have a built-in LED on pin `13`; this sketch uses `5`.

