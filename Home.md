# Overview

This remote monitoring system is intended for high-hazard dams to track water level during severe weather events. Open-source electronics and Internet of Things connectivity makes this system economical, portable, and flexible for different deployment needs and locations. The system uses the Message Queueing Telemetry Transport (MQTT) protocol to publish and subscribe data from the system to Adafruit IO, which hosts a graphic user interface (GUI) to display data in real-time and allow users to customize the sampling rate, query GPS location, and set the initial water elevation. The [botletics SIM7000A LTE shield](https://github.com/botletics/SIM7000-LTE-Shield) uses the LTE CAT-M1 standard for IoT cellular data transfer in conjuction with the Hologram Global IoT SIM card, which provides cellular service by switching between different IoT carriers (AT&T, T-Mobile just to name a few!).

![labeled_sensor](https://user-images.githubusercontent.com/67399419/181040857-7ef46c93-f750-49bf-86d8-a6c06cd629fe.png)

The system is powered by a 12V lithium ion battery that is recharged by a 10 Watt solar panel. When deployed in areas with full sun (such as on the primary spillway of a dam), deployments have lasted indefinitely. A small 3.7V LiPo battery is connected to the botletics shield (see the [botletics GitHub](https://github.com/botletics/SIM7000-LTE-Shield) for more information on use of the cellular shield) and must be changed regularly according to the LiPo voltage, which is monitored in real-time on the GUI.

## Graphic User Interface
Adafruit IO is a cloud service for IoT devices that also acts as an MQTT broker, faciliating communication between the remote monitoring system and a custom GUI. The system is monitored in real time using a GUI hosted by Adafruit IO that can be arranged to the user's needs. Feeds in Adafruit IO send and receive data from the broker and are visually displayed in graphs on the GUI. Note that if using the prewritten code, the names of the feeds must be **exactly** the same as in the sample feeds in order to function properly. 

![july_01-_dashboard](https://user-images.githubusercontent.com/67399419/181050297-e065a8b1-33cb-4a69-984d-3cf079d5d3f8.PNG)


