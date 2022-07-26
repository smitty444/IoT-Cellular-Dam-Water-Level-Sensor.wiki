# Overview

This remote monitoring system is intended for high-hazard dams to track water level during severe weather events. Open-source electronics and Internet of Things connectivity makes this system economical, portable, and flexible for different deployment needs and locations. The system uses the Message Queueing Telemetry Transport (MQTT) protocol to publish and subscribe data from the system to Adafruit IO, which hosts a graphic user interface (GUI) to display data in real-time and allow users to customize the sampling rate, query GPS location, and set the initial water elevation. [The botletics SIM7000A shield](https://github.com/botletics/SIM7000-LTE-Shield) uses the LTE CAT-M1 standard for IoT cellular data transfer in conjuction with the Hologram Global IoT SIM card, which provides cellular service by switching between different IoT carriers (AT&T, T-Mobile just to name a few!).


