# Troubleshooting
- Wi-Fi reason 202: authentication failure; verify exact credentials and WPA2-Personal settings. Reason 201: AP not found. Use 2.4 GHz, strong signal and sufficient hotspot client capacity.
- Both boards must have distinct DHCP IPs; laptop must be on same network without client isolation.
- Camera initialized does not prove streaming. Test raw port 81 stream independently. Power off before reseating ribbon cable. Use stable USB power.
- PCA9685 missing: check 3.3V logic, ground and I2C address 0x40.
- Distance -1: no valid echo; check wiring and target range. Forward remains blocked.
- Enable buzzer with a browser click; keep page open and speakers unmuted.
- If servo motion resets boards, check supply capacity. Test elevated.
