# ResQ-Paw
ESP32-based rescue robot prototype with four servo channels, ultrasonic obstacle detection, browser control, laptop audio alert and independent OV3660 camera streaming.

## Setup
1. Install Arduino IDE, Arduino ESP32 board package (modern 3.x) and Adafruit PWM Servo Driver library.
2. In each firmware folder copy `secrets.example.h` to `secrets.h` and enter the exact Wi-Fi SSID and password. Never commit secrets.h.
3. Upload esp32_cam.ino to AI Thinker ESP32-CAM using MB USB board. Upload robot_controller.ino to ESP32 Dev Module. Use 115200 upload and serial speed; camera Huge APP partition if needed.
4. Join the same 2.4 GHz Wi-Fi on laptop and both boards. Read IPs in Serial Monitor. Test camera at http://CAMERA_IP:81/stream, then close that tab.
5. Open http://CONTROLLER_IP, enter camera IP, enable buzzer, hold movement buttons or arrow keys.

See [wiring](docs/WIRING.md) and [troubleshooting](docs/TROUBLESHOOTING.md).

## Prototype limitations
Firmware is not compiled or hardware validated. Forward/backward are mirrored servo oscillations, not calibrated directional gaits. Stop holds last position; software timeout is not a hard real-time safety system. Invalid distance blocks forward. Rear obstacles are not sensed. Test elevated with accessible power disconnect. Use trusted LAN only; HTTP endpoints are unauthenticated. Camera and robot are independent. Fire/smoke AI model and training data are not included; no verified model files were supplied. Wi-Fi authentication was unresolved in the latest test.
