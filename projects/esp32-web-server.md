---
title: "ESP32 Web Server"
description: "Learn how an ESP32 hosts a local web server over Wi-Fi and provides a browser interface for sensor readings and GPIO control."
excerpt: "Connect an ESP32 to Wi-Fi and serve a local webpage to monitor sensor readings, display device status, and control low-voltage outputs."
featured_image: "../images/web-server-featured.svg"
image_alt: "ESP32 local web server controlled from a laptop and phone over Wi-Fi"
---

![ESP32 web server controlled from a browser over Wi-Fi](../images/web-server-featured.svg)


# ESP32 Web Server

An ESP32 can host a lightweight local web interface.



![ESP32 web server architecture from browser through Wi-Fi router to GPIO and sensors](../images/web-server-architecture.svg)

## Project Flow

Browser → Wi-Fi Router → ESP32 Web Server → GPIO / Sensor

Possible beginner features:

- Show sensor readings
- Turn an LED on and off
- Display device status
- Add simple control buttons

Use authentication and stronger security before exposing an embedded web server beyond a trusted local network.
