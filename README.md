Automatic Light Control Using LDR Sensor

Introduction

This project uses an Arduino Uno and an LDR sensor to automatically control an LED based on light intensity.

Components

- Arduino Uno
- LDR Sensor Module
- LED
- 220Ω Resistor
- Wokwi Simulator

Connections

Component| Arduino Pin
LDR AO| A0
LDR VCC| 5V
LDR GND| GND
LED| D9

Working Principle

1. The LDR sensor detects surrounding light.
2. Arduino reads the sensor value through analog pin A0.
3. The sensor is read every 500 milliseconds.
4. If the reading is below 500, the LED turns ON.
5. Otherwise, the LED turns OFF.

Expected Output

- Below 500: LED ON.
- 500 or above: LED OFF.

Simulation

Developed and tested using the Wokwi Arduino simulator.

Conclusion

This project demonstrates how a sensor can control an output actuator using Arduino.
