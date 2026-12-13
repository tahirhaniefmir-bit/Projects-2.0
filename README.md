# Birthday Bomb – ESP8266 NodeMCU

A harmless birthday-surprise prop using an OLED display, three LEDs, a push button and a buzzer.

## Important notes
- This build targets a **NodeMCU ESP8266**. It has Wi-Fi, not built-in Bluetooth. For Bluetooth control, use an ESP32 and adapt the pin mapping/code.
- The OLED “capacitor charging” bar is an animation only. **Do not connect or charge a high-energy capacitor** as part of this project.
- Use a low-voltage USB supply and a small active/passive buzzer suitable for the transistor driver.
- This is a theatrical birthday prop, not an explosive or ignition device. Do not add a relay-triggered capacitor discharge, explosive device, igniter or pyrotechnic load. The BOOM effect is generated electronically by the buzzer only.

## Sequence
1. OLED displays “BIRTHDAY BOMB”.
2. OLED prompts “PRESS BUTTON”.
3. Pressing the button starts a simulated 0–100% charging bar.
4. A 10-to-0 countdown runs.
5. OLED shows “00”, then the three LEDs begin a repeating dance pattern.
6. OLED reveals “YOU THOUGHT IT WAS A BOMB? SURPRISE!” and animates a cake with blinking stars.
7. The buzzer plays a short low-pitched BOOM-style sound effect, the LEDs flash together briefly, then the buzzer plays a simple Happy Birthday-style melody while the LEDs continue dancing.

## Hardware
- NodeMCU ESP8266 development board
- 0.96-inch I2C OLED, SSD1306 128×64
- 3 LEDs (green, red, yellow) and 3 × 220–330 Ω resistors
- Push button
- BC547 NPN transistor, 1 × 1 kΩ base resistor
- Small buzzer (preferably a passive piezo buzzer)
- Breadboard, jumper wires and USB power

## Wiring (NodeMCU labels)
| Part | NodeMCU connection |
|---|---|
| OLED VCC | 3V3 (check your OLED module specification) |
| OLED GND | GND |
| OLED SCL | D1 |
| OLED SDA | D2 |
| Green LED anode through 220–330 Ω | D5 |
| Red LED anode through 220–330 Ω | D6 |
| Yellow LED anode through 220–330 Ω | D7 |
| Each LED cathode | GND |
| Push button | D3 to GND |
| BC547 emitter | GND |
| BC547 collector | Buzzer negative |
| Buzzer positive | VIN/5V only if the buzzer is rated for that supply; otherwise use its rated supply |
| D0 to 1 kΩ resistor | BC547 base |
| All grounds | Common GND |

**BC547 pinout varies by manufacturer/package.** Identify collector, base and emitter from the datasheet for your exact part before wiring; do not assume the flat-face pin order. The buzzer must be a low-voltage type and its current must be within the transistor's rating.

### Boot note
D3 (GPIO0) is a boot-strap pin. Do not hold the button while powering/resetting the board; release it during boot. If this causes boot issues, move the button to a suitable non-strap GPIO and update the sketch.

## Arduino IDE setup
1. Install ESP8266 board support and select the NodeMCU 1.0 (ESP-12E Module).
2. Install libraries: **Adafruit GFX Library** and **Adafruit SSD1306**.
3. Open `Birthday_Bomb.ino`, select the correct port and upload.
4. If the OLED stays blank, check its I2C address (usually 0x3C), wiring and display size.

## Safe BOOM effect
The final reveal uses the buzzer to create a short low-frequency BOOM-style tone and flashes the LEDs together. No relay, discharge capacitor or physical blast is used.

## Safety
Keep the circuit at low voltage. Use a current-limiting resistor for every LED. Do not connect LEDs directly to GPIO pins without resistors. Do not connect a motor, relay, igniter, pyrotechnic device or high-energy capacitor. Disconnect USB before changing wiring.
