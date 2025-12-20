# Thermostatic Fan

Arduino-side support code for the **Thermostatic Fan** project.

This repo currently includes:
- An I2C LCD driver for HD44780-compatible displays via an I2C backpack: [`LiquidCrystal_I2C.h`](LiquidCrystal_I2C.h) / [`LiquidCrystal_I2C.cpp`](LiquidCrystal_I2C.cpp)
- A simple I2C address scanner sketch: [`LCD_Scanner.ino`](LCD_Scanner.ino)
- A current sensor test/calibration sketch placeholder: [`Current_Sensor.ino`](Current_Sensor.ino)
- Arduino IDE keyword mapping for the LCD library: [`keywords.txt`](keywords.txt)

## Hardware overview

![Thermostatic Fan hardware overview](media/components.png)

## Demonstration
Video Link: https://youtu.be/iHczlKJyNUk 

## Interesting techniques used

- **I2C bus scanning** to discover connected device addresses (iterates address space and checks ACK):  
  See Arduino Wire docs: https://docs.arduino.cc/language-reference/en/functions/communication/wire/

- **HD44780 4-bit initialization over an I2C GPIO expander**  
  The LCD driver sends commands/data in two nibbles (high then low) and toggles the enable line with microsecond timing.

- **Bitmask-based LCD command flags**  
  The library defines command/flag constants and composes them at runtime (clearer than “magic numbers” and easy to extend).

- **Print-compatible LCD output**  
  The LCD class derives from Arduino’s `Print`, so you can use the standard `print()` / `println()` style API:  
  https://docs.arduino.cc/language-reference/en/functions/communication/print/

- **Custom character (CGRAM) loading**  
  Supports writing up to 8 custom glyphs using the LCD CGRAM address space.

## Non-obvious tech and libraries

- **Arduino Wire (`Wire.h`)** for I2C transactions  
  https://docs.arduino.cc/language-reference/en/functions/communication/wire/

- **Arduino Print (`Print.h`)** for stream-like printing to the LCD  
  https://docs.arduino.cc/language-reference/en/functions/communication/print/

- **I2C “backpack” / GPIO expander workflow**  
  The LCD driver assumes a common LCD + I2C expander setup (often PCF8574-based) and writes the LCD control/data bits via the expander.

- **Arduino IDE library metadata** via [`keywords.txt`](keywords.txt)  
  Enables syntax highlighting for the custom LCD class and methods.

## Project structure

```text
.
├── Current_Sensor.ino
├── LCD_Scanner.ino
├── LiquidCrystal_I2C.cpp
├── LiquidCrystal_I2C.h
└── keywords.txt
