# EXPERIMENT: INTERFACING A 16×2 LCD WITH ARDUINO USING AN I2C MODULE FOR SENSOR DATA DISPLAY

## AIM

To interface a **16×2 LCD display with Arduino UNO using an I2C module** and display **a name on the LCD screeen**.

## OBJECTIVES

* To understand the operation of a 16×2 LCD.
* To interface the LCD with Arduino using an I2C module.
* To reduce the number of GPIO pins required for LCD communication.
### HARDWARE

1. Arduino UNO
2. 16×2 LCD Display
3. I2C LCD Module (PCF8574 based)
4. Jumper wires
5. USB cable
6. Computer/Laptop

### SOFTWARE

1. Arduino IDE
2. Arduino C/C++ programming language
3. LiquidCrystal_I2C library
5. USB driver for Arduino board

## COMPONENTS

### 1. Arduino UNO


Arduino UNO is the microcontroller board used to read the data and send the data to the LCD.

### 2. 16×2 LCD

A 16×2 LCD can display **16 characters in each of 2 rows**. It is used to display the temperature and humidity values.

### 3. I2C Module

The I2C module is connected to the LCD and allows communication using only two signal lines:

* SDA – Serial Data
* SCL – Serial Clock
For Arduino UNO:

* SDA → A4
* SCL → A5

## CIRCUIT CONNECTIONS
### LCD with I2C Module and Arduino UNO

| I2C LCD Pin | Arduino UNO |
| ----------- | ----------- |
| VCC         | 5V          |
| GND         | GND         |
| SDA         | A4          |
| SCL         | A5          |


> In Wokwi, use the DHT11 component and connect its DATA pin to Arduino digital pin D2.

## BLOCK DIAGRAM

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/3bdf8a87-b7f9-43c9-94bd-012848991cae" />

## I2C COMMUNICATION

I2C is a serial communication protocol used to communicate between the Arduino and LCD.

It mainly uses two communication lines:

* **SDA** – carries data
* **SCL** – carries clock signal

The I2C module reduces the number of Arduino pins required for interfacing the LCD.
## WORKING PRINCIPLE

The 16×2 LCD is interfaced with the Arduino UNO using an I2C communication module. The I2C module uses only two communication lines: SDA (Serial Data) and SCL (Serial Clock).

1. First, the Arduino UNO is connected to the computer through a USB cable to receive power and upload the program.
2. The Arduino sends the programmed name (ANGEL PRIYA) to the I2C module.
3. The I2C module receives the data through the SDA line and synchronizes communication using the SCL line.
4. The I2C module converts the received data into signals required by the LCD.
5. The 16×2 LCD displays the received name on its screen.
6. The LCD backlight helps to view the displayed name clearly.

## ALGORITHM

1. Start the program.
2. Connect the 16×2 LCD to the Arduino UNO using the I2C module.
3. Include the Wire.h and LiquidCrystal_I2C.h libraries.
4. Initialize the LCD with I2C address 0x27 and size 16×2.
5. Set the LCD cursor position to the required location.
6. Turn ON the LCD backlight.
7. Send the name ASHA to the LCD using the lcd.print() function.
8. Display the name on the LCD screen.
9. Stop the program.

## PROCEDURE

1. Connect the I2C LCD module to the Arduino UNO.
2. Connect VCC to 5V and GND to GND.
3. Connect SDA and SCL to the corresponding Arduino pins.
4. Open Arduino IDE.
5. Install the LiquidCrystal_I2C library.
6. Enter the above program.
7. Select the correct board and COM port.
8. Upload the program to the Arduino.
9. Observe the LCD display.

## ARDUINO PROGRAM

```cpp

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// Initialize LCD with I2C address 0x27
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup()
{
  lcd.init();
  lcd.backlight();

  lcd.setCursor(2, 0);
  lcd.print("ASHA");
}

void loop()
{
}

```

## OUTPUT

<img width="715" height="869" alt="image" src="https://github.com/user-attachments/assets/b8c1ab7c-9a86-44c5-bc67-791e5944af38" />

<img width="715" height="865" alt="image" src="https://github.com/user-attachments/assets/09a4fb80-c581-457d-91ce-69aec9d0a0c2" />


## RESULT

Thus, the 16×2 LCD display was successfully interfaced with the Arduino UNO using the I2C communication module. The Arduino was programmed using the Arduino IDE to display the name ASHA on the LCD screen. The I2C module helped in transferring data between the Arduino and the LCD using SDA and SCL communication pins. The LCD displayed the programmed name clearly with the help of its backlight. Hence, the experiment demonstrates the interfacing of an LCD with Arduino UNO and the successful display of text using I2C communication.
