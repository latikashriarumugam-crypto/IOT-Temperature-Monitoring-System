# IOT-Temperature-Monitoring-System
ESP32 based temperature and humidity monitoring using DHT22
IoT Temperature Monitoring System

Aim

To monitor temperature and humidity using an ESP32 microcontroller and DHT22 sensor.

Components Required

- ESP32 development board
- DHT22 temperature and humidity sensor
- Connecting wires

Working Principle

The DHT22 sensor measures the surrounding temperature and humidity. The ESP32 reads the sensor data through GPIO 15 and displays the readings through the Serial Monitor.

Circuit Connections

DHT22| ESP32
VCC| 3V3
DATA| GPIO 15
GND| GND

Software Used

- Arduino programming language
- Wokwi simulator
- ESP32
- DHTesp library

Expected Output

The Serial Monitor displays:

- Temperature in degree Celsius
- Humidity in percentage

Simulation

The project was simulated using Wokwi.

Conclusion

The IoT Temperature Monitoring System successfully measures and displays temperature and humidity using ESP32 and DHT22.
https://wokwi.com/projects/484757863020876801
