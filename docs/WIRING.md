# Wiring
| Device | Connection |
|---|---|
| PCA9685 SDA/SCL | GPIO21/GPIO22 |
| PCA9685 VCC | ESP32 3.3V |
| PCA9685 V+ | Regulated 5V servo supply |
| MG90S servos | CH0, CH1, CH4, CH5 |
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 ECHO | GPIO26 through divider: 1k from ECHO to node, 2k node to GND |
| HC-SR04 VCC | Regulated 5V |
| Grounds | Common for main ESP32, sensor and PCA9685 |
| ESP32-CAM | MB board USB, no UART wires to main board |

Do not connect 5V ECHO directly to ESP32. Do not simultaneously feed external 5V and MB USB power. Servo supply capacity must be validated under load; do not power servos from ESP32 USB. Remove temporary boot/programming straps.
