---
title: "ESP32 Ultrasonic Distance Monitor"
description: "Measure distance with an HC-SR04 and ESP32. Review the wiring, 3.3V GPIO safety, voltage-divider requirement and practical applications."
excerpt: "Use an ESP32 to read an HC-SR04 ultrasonic sensor and monitor object distance. Protect the ESP32 input from the sensor's 5V ECHO signal."
featured_image: "../images/ultrasonic-monitor-featured.svg"
image_alt: "ESP32 connected to an HC-SR04 ultrasonic sensor for distance monitoring"
---

![ESP32 ultrasonic distance monitor project](../images/ultrasonic-monitor-featured.svg)


# ESP32 Ultrasonic Distance Monitor

Use an HC-SR04 ultrasonic sensor to measure distance with an ESP32.



![HC-SR04 ECHO voltage divider circuit for safe ESP32 GPIO input](../images/ultrasonic-monitor-voltage-divider.svg)

## Typical Connections

| HC-SR04 | ESP32 |
|---|---|
| VCC | 5V supply |
| GND | GND |
| TRIG | GPIO output |
| ECHO | GPIO input* |

*Check voltage compatibility for your board. The HC-SR04 echo signal can be 5V, while ESP32 GPIO logic is generally 3.3V. Use appropriate level shifting or a voltage divider where required.

## Applications

- Obstacle detection
- Smart dustbins
- Parking distance indicators
- Robotics
- Object measurement
