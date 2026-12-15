# Smart Scale

An ESP32 bathroom scale that measures weight, heart rate and blood oxygen, shows them on a small screen and sends them to Firebase for a companion app. I made it with my partner, Nicholas, for our Bachelor's thesis at BINUS University in 2022. The app is not included.

## How it works

1. The app asks for a measurement. The scale shows a two-digit code, which the user confirms in the app.
2. The user steps on the scale, then places a finger on the oximeter.
3. The results appear on the screen and are sent to Firebase.

Without WiFi it still works as a normal scale.

## Parts and pins

| Part | GPIO |
|---|---|
| HX711 load cell amplifier: DOUT, SCK | 21, 22 |
| SSD1306 OLED and MAX30100 oximeter: SDA, SCL | 16, 17 |
| WiFi setup switch to GND | 18 |

## Set up

1. Copy `secrets.example.h` to `secrets.h` in the sketch folder and fill in your Firebase details.
2. Install these libraries: Adafruit GFX, Adafruit SSD1306, MAX30100lib, HX711 Arduino Library, WiFiManager, Firebase ESP32 Client.
3. In the Arduino IDE, set **Tools > Partition Scheme** to **Huge APP**. The sketch is too big for the default setting. Upload it and join the **SmartScaleAP** network to choose your WiFi.
4. Adjust `calibration_factor` with a known weight.

This is a student project, not a medical device.

## About the commit history

The first commit is from my original repository in 2023, with its original date. I replaced the passwords and keys in it.

## License

MIT. See [LICENSE](LICENSE).
