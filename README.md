# Laboratory 4: ADC Input, PWM Output, and DAC Output on the ESP32

## Student Information

- **Name:** Cydee S. Enad
- **Course / Section:** BCA188 - B186
- **Board Used:** ESP32-WROOM-DA (Original ESP32)
- **Port:** COM3
- **Software:** Arduino IDE 2.3.10

## Overview

This laboratory demonstrates how the ESP32 reads analog input from a potentiometer and converts it into different types of output.

Examples 3, 4, and 5 were performed separately to study the ADC, PWM, and DAC functions. The raw ADC readings and PWM duty values were recorded, while the DAC output voltage was measured using a multimeter.

The activity also explains why PWM is different from a true analog DAC output and why an ADC reading may stop increasing near its upper limit.

## Objectives

- Read analog voltage from a potentiometer using the ESP32 ADC.
- Convert raw ADC readings into PWM duty values.
- Measure DAC output voltage using a multimeter.
- Compare predicted and observed PWM duty values.
- Understand the difference between PWM and DAC signals.
- Explain why ADC readings can saturate near their limits.

## Materials and Equipment

- ESP32-WROOM-DA development board
- Potentiometer
- LED and current-limiting resistor
- Breadboard and jumper wires
- USB cable
- Computer with Arduino IDE
- Digital multimeter
- Oscilloscope (optional)

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| Potentiometer middle terminal | GPIO34 |
| Potentiometer outer terminal | 3.3V and GND |
| LED anode through resistor | GPIO19 |
| LED cathode | GND |
| DAC voltage measurement | GPIO25 |
| Multimeter ground | GND |

The potentiometer is connected as a voltage divider. Turning the knob changes the voltage supplied to GPIO34.

GPIO19 is used for PWM output to control LED brightness. GPIO25 is used for the DAC output, where the voltage is measured using a multimeter.

## Example 3: ADC Reading

The ADC converts the potentiometer's analog voltage into a digital value. The ESP32 uses a 12-bit ADC resolution, giving raw readings from 0 to 4095.

The program also reads the input voltage in millivolts.

### Source Code

```cpp
#include <Arduino.h>

const uint8_t POT_PIN = 34;

void setup() {
  Serial.begin(115200);

  analogReadResolution(12);
  analogSetPinAttenuation(POT_PIN, ADC_11db);
}

void loop() {
  const int raw = analogRead(POT_PIN);
  const uint32_t millivolts =
      analogReadMilliVolts(POT_PIN);

  Serial.print("Raw:");
  Serial.print(raw);

  Serial.print("\tMillivolts:");
  Serial.println(millivolts);

  delay(1500);
}
```

### Results

| Position | Potentiometer Position | Raw ADC Value | Measured Voltage |
|---|---|---:|---:|
| 1 | Fully counter-clockwise | 0 | 0.142 V |
| 2 | Low range (~13%) | 535 | ~0.43 V |
| 3 | Mid-high (~60%) | 2482 | 2.15 V |
| 4 | High (~70%) | 2865 | ~2.31 V |
| 5 | Higher range (~85%) | 3471 | ~2.79 V |

## Example 4: PWM Output

PWM stands for Pulse Width Modulation. It controls the LED brightness by rapidly switching the output between HIGH and LOW.

The raw ADC reading is converted into a PWM duty value from 0 to 255 using the `map()` function.

### Source Code

```cpp
#include <Arduino.h>

const uint8_t POT_PIN = 34;
const uint8_t PWM_LED_PIN = 19;

bool pwmReady = false;

void setup() {
  Serial.begin(115200);

  analogReadResolution(12);
  analogSetPinAttenuation(POT_PIN, ADC_11db);

  pinMode(PWM_LED_PIN, OUTPUT);
  digitalWrite(PWM_LED_PIN, LOW);

  pwmReady = ledcAttach(PWM_LED_PIN, 5000, 8);

  if (pwmReady) {
    ledcWrite(PWM_LED_PIN, 0);
    Serial.println("PWM initialized successfully!");
  } else {
    Serial.println("PWM setup failed. Check board/core and pin.");
  }
}

void loop() {
  if (!pwmReady) {
    return;
  }

  const int raw = analogRead(POT_PIN);

  const int duty = constrain(
      map(raw, 0, 4095, 0, 255),
      0L, 255L
  );

  ledcWrite(PWM_LED_PIN, duty);

  Serial.print("Raw: ");
  Serial.print(raw);

  Serial.print("\tPWM Duty: ");
  Serial.println(duty);

  delay(100);
}
```

### PWM Calculation

The predicted PWM duty is calculated using:

`duty = raw × 255 / 4095`

The decimal part is dropped, matching the Arduino `map()` function.

The duty cycle percentage is calculated using:

`Duty Cycle (%) = duty / 255 × 100`

### Results

| Position | Raw ADC | Predicted Duty | Observed Duty | Duty Cycle | Match |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 0 | 0.0% | Yes |
| 2 | 535 | 33 | 33 | 12.9% | Yes |
| 3 | 2482 | 154 | 154 | 60.4% | Yes |
| 4 | 2865 | 178 | 178 | 69.8% | Yes |
| 5 | 3471 | 216 | 216 | 84.7% | Yes |

As the potentiometer was turned up, the PWM duty increased and the LED became brighter.

## Example 5: DAC Output

The DAC converts a digital code into a steady analog voltage. The original ESP32 has two 8-bit DAC channels: GPIO25 and GPIO26.

The DAC code ranges from 0 to 255.

### Source Code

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

### DAC Voltage Calculation

The expected DAC voltage is calculated using:

`Vout ≈ (DAC code / 255) × 3.3 V`

### Results

| DAC Code | Predicted Voltage | Measured Voltage | Difference |
|---|---:|---:|---:|
| 0 | 0.00 V | 0.16 V | +0.16 V |
| 64 | 0.83 V | 0.83 V | 0.00 V |
| 128 | 1.66 V | 1.65 V | -0.01 V |
| 192 | 2.49 V | 2.41 V | -0.08 V |
| 255 | 3.30 V | 3.15 V | -0.15 V |

The DAC voltage increased as the programmed code increased. The measured values were close to the predicted values, with small differences at the lowest and highest settings.

## PWM and DAC Comparison

| Feature | PWM | DAC |
|---|---|---|
| Signal type | Digital switching signal | Analog voltage |
| Output pin | GPIO19 | GPIO25 |
| Output behavior | Switches between HIGH and LOW | Produces a steady voltage |
| Value control | Duty cycle | DAC code |
| Measurement | Serial Monitor or oscilloscope | Multimeter |

PWM is not the same as DAC because PWM rapidly switches between 0V and 3.3V. The duty cycle determines how long the signal stays HIGH.

The DAC produces an actual analog voltage. For example, a DAC code of 128 produces approximately 1.65V on GPIO25.

An LED appears dimmer with PWM because it switches ON and OFF very quickly. The eye perceives the average brightness.

**Equipment note:** PWM measurements are not reported as DAC measurements. GPIO19 is used for PWM, while GPIO25 is used for DAC voltage measurements.

## Oscilloscope Comparison

The oscilloscope was not available during the activity.

| Signal | Pin | Expected Waveform |
|---|---|---|
| PWM | GPIO19 | Fast square wave switching between 0V and 3.3V at 5000Hz |
| DAC | GPIO25 | Flat, steady voltage that changes according to the DAC code |

If an oscilloscope is available, the PWM waveform should show changing HIGH time as the duty increases. The DAC waveform should remain at a steady voltage level for each code.

## Discussion

### Why PWM is Different from DAC

PWM is a digital signal that switches between HIGH and LOW. The duty cycle determines the percentage of time the signal stays HIGH.

The DAC produces a real analog voltage that stays at a particular level. For example, code 128 produces approximately 1.65V.

Although a multimeter may show an average voltage when measuring PWM, this does not make it a DAC signal. The actual PWM pin continues switching rapidly between 0V and 3.3V.

### Why an ADC Endpoint May Saturate

The ESP32 ADC has a 12-bit resolution, meaning it can produce values from 0 to 4095.

When the input voltage reaches or exceeds the upper measurable limit, the ADC reading stays at 4095 even if the voltage continues to increase. This is called saturation.

The ADC is also not perfectly linear near its endpoints. In this experiment, a raw reading of 0 still reported 142mV, while a raw reading of 2482 reported 2.15V instead of the 2.00V expected from a straight-line calculation.

This shows that the ADC may have some measurement error near its limits.

## Conclusion

In this laboratory, Examples 3, 4, and 5 were successfully performed to demonstrate ADC input, PWM output, and DAC output on the ESP32.

The ADC readings increased as the potentiometer was turned up. The PWM duty values matched the predicted calculations, confirming the `map()` formula used in the program.

The DAC produced different steady voltages based on the programmed codes. The measured voltages were close to the predicted values, with small differences at the low and high endpoints.

The main lesson is that PWM and DAC are different types of signals. PWM switches a digital output between HIGH and LOW, while DAC produces an actual analog voltage. The activity also demonstrated that ADC readings are not perfectly linear and may saturate near their limits.

### Laboratory 4 Demonstration Video

[Watch my Laboratory 4 demonstration]([PASTE_YOUR_GOOGLE_DRIVE_LINK_HER](https://drive.google.com/drive/folders/1LZj4PyoiBP4j8OMdSjeOu1zl5H3-6Dtz?usp=drive_link)E)

## Submission Checklist

- [ ] Example 3 source code
- [ ] Example 4 source code
- [ ] Example 5 source code
- [ ] Predicted and observed PWM duty table
- [ ] Predicted and measured DAC voltage table
- [ ] Short comparison of predicted and observed results
- [ ] Screenshots of Serial Monitor and measurement setup
