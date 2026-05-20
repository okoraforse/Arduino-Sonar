## Arduino-Sonar
A compact, real-time distance detection system built on Arduino, using ultrasonic sensing technology. It is based on the same fundamental principle behind submarine sonars, self driving vehicles, and industrial collision avoidance systems.

### What It Does
The Arduino-Sonar measures the distance between the sensor and any object in its path with high accuracy, triggers proximity alerts, and compensates for environmental variables like temperature to maintain reliable readings across different conditions.

### Real World Applications
The technology behind this project powers some of the most critical systems in the world:
....* Automotive — parking sensors and collision avoidance in modern vehicles
....* Robotics — obstacle detection and navigation for autonomous robots
....* Industrial — object detection and proximity sensing on factory floors
....* Marine — the same pulse-echo principle used in naval sonar systems
....* Smart Home — occupancy detection and automated lighting systems

### How It Works
A 40kHz ultrasonic pulse is fired and the return echo is timed. Distance is derived from:

`d = (t × v_sound) / 2`

To push accuracy further, the system compensates for temperature in real time using:

`v_sound = 331.3 + 0.606 × T (m/s)`

This ensures reliable readings regardless of environmental conditions.

### Components
....* Arduino Uno/Nano
....* HC-SR04 Ultrasonic Sensor
....* Active Buzzer / LED
....* DHT11 Temperature & Humidity Sensor
....* Breadboard + Jumper Wires
