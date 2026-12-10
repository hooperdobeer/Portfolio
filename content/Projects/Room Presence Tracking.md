## Room Presence Tracking with ESP32 & Home Assistant 
tags: #iot #home-assistant #mqtt  #esp32

## Problem

I wanted my home automation to know which room I'm in, without cameras or extra wearables.

## What I did

- Flashed two **ESP32** boards with **ESPresense** and placed them in different rooms
- Connected them to **Home Assistant** via **MQTT** (Mosquitto broker)
- Kept IoT devices on an isolated guest network and wrote a firewall rule allowing only MQTT traffic to Home Assistant
- Tracked my smartwatch's Bluetooth signal to determine the nearest room

## Tools

ESP32 · ESPresense · MQTT / Mosquitto · Home Assistant · network segmentation

## Result

[Describe what it does now — e.g. which automations use room presence.]