# 🌡️ Arduino LM35 Temperature Monitoring System

A simple embedded **temperature monitoring system** built using an **Arduino UNO, LM35 temperature sensor, and 16×2 I2C LCD**.

The LM35 provides an analog voltage proportional to temperature. The Arduino reads the sensor through analog pin **A0**, converts the reading into degrees Celsius, displays the live temperature on the LCD, and sends the readings to the Serial Monitor for logging.

## 🎯 Objective

* Measure temperature using an LM35 sensor
* Process the sensor signal using Arduino UNO
* Display the live temperature on a 16×2 I2C LCD
* Send temperature readings through the Serial interface
* Demonstrate a **sensor → controller → display → logging** workflow

## 🛠️ Components Required

| Component    |    Quantity | Purpose                 |
| ------------ | ----------: | ----------------------- |
| Arduino UNO  |           1 | Main controller and ADC |
| LM35         |           1 | Temperature sensing     |
| 16×2 I2C LCD |           1 | Temperature display     |
| Breadboard   |           1 | Circuit assembly        |
| Jumper wires | As required | Connections             |
| USB cable    |           1 | Programming and power   |

### Software

* Arduino IDE
* `LiquidCrystal_I2C` library

## 🔌 Circuit Connections

| Device  | Pin | Arduino UNO |
| ------- | --- | ----------- |
| LM35    | VCC | 5V          |
| LM35    | OUT | A0          |
| LM35    | GND | GND         |
| I2C LCD | VCC | 5V          |
| I2C LCD | GND | GND         |
| I2C LCD | SDA | A4 / SDA    |
| I2C LCD | SCL | A5 / SCL    |

> ⚠️ **Important:** LM35 packages can have different physical pin arrangements. Confirm the VCC, OUT, and GND pins using the datasheet for your specific sensor before powering the circuit.

## ⚙️ How It Works

1. The **LM35** senses the surrounding temperature and produces an analog output voltage.
2. Arduino UNO reads the analog signal through **A0**.
3. The Arduino's 10-bit ADC converts the signal into a digital value.
4. The program converts the ADC value into voltage and then into temperature in °C.
5. The calculated temperature is displayed on the **16×2 I2C LCD**.
6. The same temperature and ADC reading are printed to the **Serial Monitor every second at 9600 baud**.

## 💻 Arduino Code

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

const int TEMP_PIN = A0;

void setup() {
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Temperature:");

  lcd.setCursor(0, 1);
  lcd.print("Starting...");

  delay(1000);
  lcd.clear();
}

void loop() {
  int rawValue = analogRead(TEMP_PIN);

  float voltage = rawValue * (5.0 / 1023.0);
  float temperatureC = voltage * 100.0;

  lcd.setCursor(0, 0);
  lcd.print("Temp: ");
  lcd.print(temperatureC, 1);
  lcd.write((byte)223);
  lcd.print("C ");

  lcd.setCursor(0, 1);
  lcd.print("Raw: ");
  lcd.print(rawValue);
  lcd.print(" ");

  Serial.print("Temperature: ");
  Serial.print(temperatureC, 1);
  Serial.print(" C | ADC: ");
  Serial.println(rawValue);

  delay(1000);
}
```

The conversion uses approximately **10 mV/°C**, and the LCD is configured at the commonly used I2C address `0x27`.

## 🚀 Setup and Upload

1. Open **Arduino IDE**.
2. Connect the Arduino UNO using USB.
3. Install the `LiquidCrystal_I2C` library if required.
4. Select **Tools → Board → Arduino UNO**.
5. Select the correct COM/USB port.
6. Paste the Arduino code.
7. Click **Verify**.
8. Click **Upload**.
9. Open the Serial Monitor.
10. Set the baud rate to **9600**.
11. Observe the temperature on the LCD and Serial Monitor.

## 📺 Expected Output

### LCD

```text
Temp: 27.4°C
Raw: 560
```

### Serial Monitor

```text
Temperature: 27.4 C | ADC: 560
Temperature: 27.5 C | ADC: 562
Temperature: 27.5 C | ADC: 561
```

These are example outputs from the project documentation.

## 🧪 Troubleshooting

* **LCD blank:** Check VCC/GND, SDA=A4, SCL=A5, and LCD contrast.
* **LCD not responding:** Check the I2C address. `0x27` is common, while `0x3F` is another common address.
* **Incorrect temperature:** Verify the LM35 orientation and ensure OUT is connected to A0.
* **Serial Monitor empty:** Check the COM port and make sure the baud rate is **9600**.

## 📸 Project Evidence

Add the following to your GitHub repository:

* Circuit photograph/screenshot
* Arduino IDE code screenshot
* Serial Monitor screenshot
* 30–60 second demonstration video

A good circuit photo should show the Arduino UNO, LM35, breadboard, LCD, and jumper wires, with the LCD powered on and displaying a live value.

## ✅ Result

The temperature-monitoring system successfully reads the LM35 sensor output using Arduino UNO, displays the calculated temperature on a 16×2 I2C LCD, and logs the readings through the Serial Monitor.

## 📁 Suggested Repository Structure

```text
arduino-lm35-temperature-monitor/
│
├── README.md
├── temperature_monitor/
│   └── temperature_monitor.ino
│
├── images/
│   ├── circuit.jpg
│   ├── lcd_output.jpg
│   └── serial_monitor.jpg
│
└── video/
    └── demo-link.txt
```

## 📜 License

This project is intended for educational and demonstration purposes.
