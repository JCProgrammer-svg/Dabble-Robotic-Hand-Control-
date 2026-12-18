# Bluetooth Motor & Servo Controller (Dabble + Arduino)

An Arduino sketch that lets you drive a two-motor robot with a robotic hand and two servos from your smartphone over Bluetooth, using the [Dabble](https://thestempedia.com/docs/dabble/) app. The **Motor Control** module handles driving and servos, while the phone's **Sensor** module (proximity and accelerometer) triggers a gripper and two extra motors.

## Features

- **Dual DC motor drive** with PWM speed control through the Dabble Motor Control module
- **Two servos** controlled from the app (pins 10 and 11)
- **Gripper / "hand" servo** (pin 9) that opens and closes using the phone's proximity sensor
- **Tilt control** of two extra motors (pins 7 and 8) using the phone's accelerometer X-axis
- Reduced compile size by including only the Dabble modules in use

## Hardware Required

| Component | Qty | Notes |
|---|---|---|
| Arduino Uno / Nano / Mega | 1 | Uno/Nano use SoftwareSerial for Bluetooth |
| Bluetooth module (HC-05 / HC-06 or similar) | 1 | Keep baud rate at or below 38400 on Uno/Nano |
| Motor driver (e.g. L298N / L293D) | 1 | Drives the two main DC motors |
| DC motors | 2 | Main drive motors |
| Servo motors | 3 | Servo 1, Servo 2, and the hand/gripper |
| Extra DC motors (via driver/transistor) | 2 | Tilt-controlled |
| External power supply | 1 | Do not power motors from the Arduino 5V pin |

## Pin Configuration

### Main drive motors (Dabble Motor Control)

| Function | Pin |
|---|---|
| Motor 1 PWM | 6 |
| Motor 1 DIR1 | 4 |
| Motor 1 DIR2 | 7 |
| Motor 2 PWM | 5 |
| Motor 2 DIR1 | 8 |
| Motor 2 DIR2 | 12 |

### Servos

| Function | Pin |
|---|---|
| Servo 1 | 11 |
| Servo 2 | 10 |
| Hand (gripper) | 9 |

### Tilt-controlled motors

| Function | Pin |
|---|---|
| `motor1` | 8 |
| `motor2` | 7 |

### Bluetooth (Arduino Uno / Nano)

| Arduino | Bluetooth module |
|---|---|
| 2 | TX |
| 3 | RX |

On an **Arduino Mega**, connect the Bluetooth module to the **Serial3** pins instead.

> ⚠️ **Pin conflict:** `motor1` (pin 8) is the same pin as `Dir1_m2`, and `motor2` (pin 7) is the same pin as `Dir2_m1`. These pins are driven by both the Dabble motor driver and the tilt logic, so they will interfere with each other. Move the tilt motors to unused pins (for example A0 and A1, or 13) before wiring.

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- **Dabble** library (install from Library Manager)
- **Servo** library (bundled with the Arduino IDE)
- **Dabble app** on your phone ([Android](https://play.google.com/store/apps/details?id=io.dabbleapp) / [iOS](https://apps.apple.com/app/dabble/id1472432775))

## Setup

1. Install the Dabble library from **Sketch > Include Library > Manage Libraries**.
2. Wire the hardware according to the pin tables above.
3. Open `New_code.ino` in the Arduino IDE and upload it to your board.
4. Pair your phone with the Bluetooth module.
5. Open the Dabble app, connect to the module, and select the **Motor Control** module. Enable the **Sensor** module features (proximity and accelerometer) as needed.

## How It Works

The sketch defines `CUSTOM_SETTINGS` and enables only `INCLUDE_SENSOR_MODULE` and `INCLUDE_MOTORCONTROL_MODULE` to keep the compiled size small. In every `loop()` cycle it:

1. Refreshes phone data with `Dabble.processInput()`.
2. Runs `rhand()` to move the gripper based on the proximity sensor.
3. Writes the app's servo angles to `servo1` and `servo2`.
4. Runs both main motors with `Control.runMotor1()` and `Control.runMotor2()`.
5. Reads the accelerometer X-axis to drive the extra motors.

### Controls

| Input | Action |
|---|---|
| Motor Control module (app) | Drives main motors 1 and 2 and sets angles for servos 1 and 2 |
| Proximity value `5` | Hand servo moves to **180°** |
| Proximity value `0` | Hand servo moves to **20°** |
| Accelerometer X `>= 7` (tilt one way) | `motor1` HIGH, `motor2` LOW |
| Accelerometer X `<= -7` (tilt the other way) | `motor2` HIGH, `motor1` LOW |
| Accelerometer X between -7 and 7 | Both extra motors OFF |

## Configuration

| Setting | Where | Default |
|---|---|---|
| Serial monitor baud rate | `Serial.begin(9600)` | 9600 |
| Bluetooth baud rate | `Dabble.begin(9600)` | 9600 (match your module) |
| Gripper open / closed angles | `hand.write(180)` / `hand.write(20)` in `rhand()` | 180° / 20° |
| Tilt threshold | `Sensor.getAccelerometerXaxis()` comparisons | ±7 |

## Troubleshooting

- **Bluetooth won't connect:** Check TX/RX are crossed (module TX to Arduino pin 2, module RX to pin 3 on Uno/Nano) and the baud rate matches the module.
- **Upload fails on Uno/Nano:** Disconnect the Bluetooth module from pins 0/1 if used, since they share the USB serial.
- **Motors twitch or behave oddly:** See the pin conflict note above and use a separate power supply for motors.
- **Servos jitter:** Power servos from an external 5V supply with a shared ground.

## Possible Improvements

- Remove the `delay()` calls in `rhand()` and the tilt logic to keep the loop responsive.
- Read each sensor value once per loop instead of calling the getter repeatedly.
- Add a dead zone or smoothing to the accelerometer readings.

## Credits

Built on the [Dabble library](https://thestempedia.com/docs/dabble/motor-control-module/) by STEMpedia.

## License

Add your preferred license here (for example MIT).
