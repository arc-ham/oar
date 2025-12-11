# Object Avoidance Robot with Speed Control

## Overview

This Arduino sketch implements an **autonomous obstacle-avoiding robot** that navigates its environment intelligently. The robot uses an ultrasonic sensor to detect obstacles, a servo motor to scan the surrounding space, and an L298N motor driver to control two DC motors for movement and steering.

## Features

- **Autonomous Navigation**: Robot moves forward continuously while scanning for obstacles
- **Intelligent Obstacle Detection**: Uses ultrasonic sensor to detect obstacles up to 200 cm away
- **Dynamic Path Planning**: Analyzes left and right paths and chooses the clearest direction
- **Adjustable Speed Control**: Motor speed can be modified via PWM (0-255 range)
- **Smooth Servo Scanning**: Servo motor rotates left and right to evaluate navigation options
- **Safety First**: Stops, reverses, and evaluates surroundings when an obstacle is detected

## Hardware Requirements

### Microcontroller
- **Arduino Board** (Uno, Mega, or compatible)

### Motors & Motor Driver
- **L298N Dual Motor Driver Module**
- **2x DC Motors** (for left and right movement)
- **1x Servo Motor** (for sensor orientation)

### Sensors
- **HC-SR04 Ultrasonic Sensor** (distance detection)

### Connections

#### Motor A (Left Motor)
| Component | Arduino Pin |
|-----------|------------|
| ENA (Speed) | Pin 11 (PWM) |
| IN1 (Forward) | Pin 4 |
| IN2 (Backward) | Pin 5 |

#### Motor B (Right Motor)
| Component | Arduino Pin |
|-----------|------------|
| ENB (Speed) | Pin 3 (PWM) |
| IN3 (Forward) | Pin 6 |
| IN4 (Backward) | Pin 7 |

#### Ultrasonic Sensor
| Component | Arduino Pin |
|-----------|------------|
| TRIG | A2 |
| ECHO | A1 |

#### Servo Motor
| Component | Arduino Pin |
|-----------|------------|
| Signal | Pin 10 |

## Installation

### Required Libraries
```cpp
#include <Servo.h>
#include <NewPing.h>
```

**Installation Steps:**
1. Open Arduino IDE
2. Navigate to **Sketch → Include Library → Manage Libraries**
3. Search for and install:
   - `Servo` (included with Arduino IDE)
   - `NewPing` by Tim Eckel

### Upload Code
1. Connect your Arduino board via USB
2. Select the correct board and COM port in Arduino IDE
3. Copy the code from `obg.ino` into the Arduino IDE
4. Click **Upload** (Ctrl+U)

## Configuration

Modify these parameters in the code to customize robot behavior:

```cpp
#define maximum_distance 200      // Max distance sensor can detect (cm)
const int OBSTACLE_DISTANCE = 45; // Distance threshold to trigger avoidance (cm)
int motorSpeed = 200;             // Motor speed (0-255, start low and increase)
```

### Timing Adjustments
- **Servo scanning delay**: Change `delay(500)` in `lookLeft()` and `lookRight()` functions
- **Turn duration**: Modify `delay(350)` in `turnLeft()` and `turnRight()` functions
- **Ping rate**: Adjust `delay(70)` in `readPing()` function

## Code Structure

### Main Functions

**`setup()`**: Initializes all pins as outputs and centers the servo motor

**`loop()`**: Main control loop that continuously reads distance and makes navigation decisions

### Sensor Functions

- **`readPing()`**: Reads distance from ultrasonic sensor; returns 250 cm if no signal detected
- **`lookRight()`**: Points servo right (30°), reads distance, returns to center
- **`lookLeft()`**: Points servo left (150°), reads distance, returns to center

### Motor Control Functions

- **`moveStop()`**: Stops both motors by setting speed to 0
- **`moveForward()`**: Both motors rotate forward at `motorSpeed`
- **`moveBackward()`**: Both motors rotate backward at `motorSpeed`
- **`turnRight()`**: Left motor forward, right motor backward; holds for 350ms
- **`turnLeft()`**: Left motor backward, right motor forward; holds for 350ms

## Operation Flow

1. **Initialization**: Servo centers at 90°
2. **Continuous Loop**:
   - Read distance from ultrasonic sensor
   - If obstacle detected (≤45 cm):
     - Stop robot
     - Reverse for 400ms
     - Scan left and right
     - Turn toward the clearest path
   - If path clear:
     - Continue moving forward

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Robot doesn't move | Check motor connections and L298N power supply |
| Ultrasonic sensor not detecting | Verify TRIG and ECHO pins; ensure HC-SR04 power supply |
| Servo doesn't rotate | Check servo pin (Pin 10); verify servo power |
| Inconsistent obstacle detection | Increase `OBSTACLE_DISTANCE` value or check sensor alignment |
| Robot moves too slowly/fast | Adjust `motorSpeed` value (0-255) |

## Optimization Tips

- **Increase responsiveness**: Reduce delays in main loop
- **Smoother turns**: Increase turn duration (`delay(350)`)
- **Better accuracy**: Increase servo scanning delay for more stable readings
- **Prevent oscillation**: Adjust `OBSTACLE_DISTANCE` threshold appropriately
- **Balanced movement**: Ensure both motors have similar specifications

## Future Enhancements

- Add IR sensors for edge detection (cliff avoidance)
- Implement PID control for more precise motor speed
- Add bumper switches for physical collision detection
- Integrate with wireless modules (Bluetooth/WiFi) for remote control
- Implement memory-based pathfinding to map explored areas

## License

This project is provided as-is for educational and hobbyist purposes.

## References

- **Arduino Servo Library**: https://www.arduino.cc/reference/en/libraries/servo/
- **NewPing Library**: https://bitbucket.org/teckel12/arduino-new-ping/
- **L298N Motor Driver**: Dual H-Bridge DC Motor Driver
- **HC-SR04 Ultrasonic Sensor**: Distance measurement range 2-400 cm

## Author Notes

This code is designed for educational purposes and robotic projects. Start with lower motor speeds and test thoroughly before operating the robot autonomously. Ensure all hardware connections are secure before powering on the system.