WiFi-Based Embedded Web Server for Actuator Control 
•	Developed a self-contained web server on STM32F4 interfaced with ESP8266 module for remote control of four actuators (valve, pump, light, gripper) via browser interface.
•	 Implemented interrupt-driven UART communication with custom circular buffers and AT-command sequencer for ESP8266 initialization, STA mode configuration, and TCP server hosting on port 80.
•	 Engineered lightweight HTTP request parser with state-machine logic for dynamic HTML page serving and integrated GPIO abstraction layer for real-time actuator control and state feedback.
