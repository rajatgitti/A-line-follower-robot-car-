# A-line-follower-robot-car-# 🚗 Arduino Line Follower Robot

An autonomous line-following robot built using Arduino UNO, IR sensors, and the L298N motor driver. The robot detects a black line on a white surface and continuously adjusts motor speed to follow the path.

---

## Features

- Autonomous line tracking
- Real-time direction correction
- Differential drive control
- Lightweight Arduino implementation
- Easy hardware integration

---

## Hardware Used

- Arduino UNO
- L298N Motor Driver
- 2 × IR Line Sensors
- DC Geared Motors
- Robot Chassis
- 7.4V Battery Pack

---

## Working Principle

The robot continuously reads data from two IR sensors.

| Left Sensor | Right Sensor | Action |
|-------------|--------------|--------|
| Black | Black | Move Forward |
| White | Black | Turn Left |
| Black | White | Turn Right |
| White | White | Stop |

The Arduino processes sensor input and controls motor speed through PWM signals.

---

## Circuit Connections

### Left Motor

ENA → D5

IN1 → D8

IN2 → D9

### Right Motor

ENB → D6

IN3 → D10

IN4 → D11

### Sensors

Left Sensor → A0

Right Sensor → A1

---

## Folder Structure

```
Arduino/
    LineFollower.ino
docs/
hardware/
images/
```

---

## Future Improvements

- PID Line Following
- Obstacle Detection
- Bluetooth Control
- WiFi Monitoring
- Speed Optimization

---

## Technologies

- Arduino IDE
- Embedded C++
- PWM Motor Control
- IR Sensor Interface

---

## License

MIT License
