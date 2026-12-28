---
title: "Wi-Fi Controlled LED with ESP32"
description: "Control an LED from a browser using an ESP32, Wi-Fi, a lightweight HTTP server and a GPIO output."
excerpt: "Build a beginner IoT project that connects an ESP32 to Wi-Fi and switches an LED from a simple browser-based control page."
featured_image: "../images/wifi-led-featured.svg"
image_alt: "ESP32 board controlling an LED from a browser over Wi-Fi"
---

![Wi-Fi controlled LED using an ESP32 and browser interface](../images/wifi-led-featured.svg)


# Wi-Fi Controlled LED with ESP32

This project introduces Wi-Fi, HTTP requests, a simple web server, and GPIO control.



![ESP32 Wi-Fi LED control sequence from network connection to GPIO output](../images/wifi-led-flow.svg)

## How It Works

1. ESP32 connects to Wi-Fi.
2. A small web server runs on the ESP32.
3. A browser sends a request.
4. ESP32 changes the LED GPIO state.

Extend it to multiple LEDs or other low-voltage outputs.
