# Obstacle detector car with two sensors

Autonomous obstacle-avoidance robot car built on Arduino Uno using an H-bridge motor driver, four DC motors, and two HC-SR04 ultrasonic sensors.

## Required hardware

- Arduino Uno
- L298N or compatible H-bridge motor driver
- 4 DC motors with chassis and wheels
- 2 HC-SR04 ultrasonic sensors (front left and front right)
- Battery power supply (12V to motor driver, shared ground with Arduino)

## Pinout

| Component | Signal | Arduino pin |
|---|---|---|
| Sensor 1 (front left) | trig1 | 4 |
| Sensor 1 (front left) | echo1 | 7 |
| Sensor 2 (front right) | trig2 | 11 |
| Sensor 2 (front right) | echo2 | 3 |
| Motor driver | in1 | 5 |
| Motor driver | in2 | 6 |
| Motor driver | in3 | 9 |
| Motor driver | in4 | 10 |

## Obstacle avoidance behavior

Every 300 ms, `obstacle_detector_car.ino` measures both front sensors (`d1` and `d2`, in centimeters) and logs readings over Serial at 9600 baud:

- `d1 > 20` and `d2 > 20`: drives forward.
- `d1 <= 20` and `d2 > 20`: stops briefly and steers away from the left obstacle.
- `d1 > 20` and `d2 <= 20`: stops briefly and steers away from the right obstacle.
- `d1 <= 10` and `d2 <= 10`: reverses briefly to clear front obstacles.

## Upload

1. Open `obstacle_detector_car.ino` in the Arduino IDE.
2. Select Arduino Uno and its serial port, then upload the sketch.
3. Disconnect USB and power the car from the battery pack.
