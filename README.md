# Laboratory Activity: Potentiometer, PWM, and DAC

## Overview

This activity explores how an ESP32 reads an analog input from a potentiometer and uses the readings to control PWM and DAC outputs. The potentiometer is tested at five different positions, and the corresponding raw readings and predicted PWM duty values are recorded.

The DAC output is also measured at five code settings using a supported original ESP32. If an oscilloscope is available, the PWM waveform on GPIO19 is compared with the DAC output on GPIO25.

## Objectives

- Read analog values from a potentiometer using the ESP32 ADC.
- Calculate the predicted PWM duty for different raw input values.
- Measure DAC output voltages at five code settings.
- Compare PWM and DAC signals using an oscilloscope.
- Understand ADC saturation and the difference between PWM and DAC outputs.

## Equipment and Components

- Original ESP32 development board with DAC support
- Potentiometer (10 kΩ)
- Breadboard
- Jumper wires
- USB cable
- Digital multimeter
- Oscilloscope (optional)

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| Potentiometer left terminal | 3.3V |
| Potentiometer middle terminal | GPIO34 |
| Potentiometer right terminal | GND |
| PWM output | GPIO19 |
| DAC output | GPIO25 |

The potentiometer is used as a voltage divider. Turning its knob changes the voltage supplied to GPIO34, allowing the ESP32 to read different analog values.

GPIO19 is used for the PWM output, while GPIO25 is used for the DAC output. These pins are available on supported original ESP32 boards.

## Sketch 1: Potentiometer Reading

This sketch reads the analog input from the potentiometer and displays the raw ADC value in the Serial Monitor.

```cpp
const int potPin = 34;

void setup() {
  Serial.begin(115200);
}

void loop() {
  int rawValue = analogRead(potPin);

  Serial.print("Raw ADC Value: ");
  Serial.println(rawValue);

  delay(500);
}
```

## Sketch 2: Potentiometer to PWM

This sketch reads the potentiometer value and converts it into a PWM duty value. The PWM signal is generated on GPIO19.

```cpp
const int potPin = 34;
const int pwmPin = 19;

const int pwmChannel = 0;
const int pwmFrequency = 5000;
const int pwmResolution = 8;

void setup() {
  Serial.begin(115200);

  ledcSetup(pwmChannel, pwmFrequency, pwmResolution);
  ledcAttachPin(pwmPin, pwmChannel);
}

void loop() {
  int rawValue = analogRead(potPin);

  int duty = map(rawValue, 0, 4095, 0, 255);

  ledcWrite(pwmChannel, duty);

  Serial.print("Raw ADC: ");
  Serial.print(rawValue);

  Serial.print(" | PWM Duty: ");
  Serial.println(duty);

  delay(500);
}
```

## Sketch 3: DAC Output
```cpp
#include <Arduino.h>

const int DAC_PIN = 25;

void setup() {
  Serial.begin(115200);
  dacWrite(DAC_PIN, 0);
}

void loop() {
  dacWrite(DAC_PIN, 0);
  Serial.println("DAC code: 0");
  delay(10000);

  dacWrite(DAC_PIN, 64);
  Serial.println("DAC code: 64");
  delay(10000);

  dacWrite(DAC_PIN, 128);
  Serial.println("DAC code: 128");
  delay(10000);

  dacWrite(DAC_PIN, 192);
  Serial.println("DAC code: 192");
  delay(10000);

  dacWrite(DAC_PIN, 255);
  Serial.println("DAC code: 255");
  delay(10000);
}
```
What the code does: It outputs five DAC codes (0, 64, 128, 192, 255) on GPIO25, holding each one for 10 seconds. The 10-second delay gives enough time to read the voltage on a multimeter.
