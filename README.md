# 🌡️ Automatic Fan Speed Control Using Temperature Sensor

An embedded systems project built on **Arduino UNO** that automatically regulates DC fan speed based on ambient temperature, using a **TMP36 temperature sensor** and **PWM (Pulse Width Modulation)**.

**Author:** PILLA JOSHI — B.Tech, Electronics and Communication Engineering

---

## 📖 Overview

Manual fan control is inefficient — fans are often left running at full speed regardless of actual cooling needs, or forgotten and left on, wasting power. This project solves that with a closed-loop, temperature-responsive control system:

- A **TMP36 analog temperature sensor** continuously monitors ambient temperature.
- The **Arduino UNO** reads the sensor voltage and converts it into a temperature value.
- Based on the temperature, the Arduino adjusts a **PWM signal** that drives an **NPN transistor**, which in turn controls the DC fan's speed.
- A **flyback diode** protects the transistor from voltage spikes caused by the motor's inductive load.

No manual intervention is needed — the fan speeds up as it gets hotter and slows down / switches off as it cools, saving power and reducing noise.

---

## ⚙️ How It Works

1. The TMP36 sensor outputs an analog voltage proportional to temperature, read on Arduino pin **A0**.
2. The reading is converted to °C using the scale factor `0.488 °C per ADC unit`.
3. Based on the computed temperature, the Arduino sets a PWM duty cycle on pin **D9**:

   | Temperature | Fan State | PWM Value | Duty Cycle |
   |---|---|---|---|
   | Below 23 °C | OFF | 0 | 0% |
   | 23 °C – 33 °C | Medium speed | 128 | ≈ 50% |
   | 33 °C and above | Full speed | 255 | 100% |

4. Since the Arduino I/O pin can't drive a motor directly, the **NPN transistor** acts as a current-controlled switch: the PWM signal drives its base (through resistor R1), while its collector–emitter path switches the higher-current motor circuit.
5. The **flyback diode (D1)** across the motor absorbs the reverse-voltage spike generated when the transistor switches off, protecting it from damage.
6. The cycle repeats every **500 ms**, with each reading logged to the Serial Monitor.

---

## 🔩 Components Required

| Component | Function |
|---|---|
| Arduino UNO | Main microcontroller — reads sensor, computes PWM |
| TMP36 Temperature Sensor | Senses ambient temperature (analog output) |
| NPN Transistor | Switches/amplifies power to the DC motor |
| PN-Junction (Flyback) Diode | Protects transistor from inductive voltage spikes |
| Base Resistor (R1) | Limits current into the transistor's base |
| DC Motor (Fan) | Actuator representing the fan |
| Breadboard & Jumper Wires | Circuit prototyping |
| 5V Power Supply | Powers the motor circuit |

---

## 🔌 Pin Connections

| Component | Pin | Arduino Pin |
|---|---|---|
| TMP36 Sensor | Output (Vout) | A0 (Analog In) |
| Transistor Base (via R1) | Base | D9 (PWM Out) |
| DC Motor | + terminal | External 5V (via transistor) |
| Flyback Diode | Across motor terminals | — |

---

## 💻 Arduino Source Code

```cpp
const int tempPin = A0;
const int fanPin = 9;
int tempC;
int pwmValue;

void setup() {
  pinMode(fanPin, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(tempPin);
  tempC = sensorValue * 0.488;

  if (tempC < 23) {
    pwmValue = 0;
  }
  else if (tempC >= 23 && tempC < 33) {
    pwmValue = 128;
  }
  else {
    pwmValue = 255;
  }

  analogWrite(fanPin, pwmValue);

  Serial.print("Temperature: ");
  Serial.print(tempC);
  Serial.print(" C | PWM: ");
  Serial.println(pwmValue);

  delay(500);
}
```

---

## 🧪 Simulation & Test Results

The circuit was tested across three temperature conditions to validate each control branch:

| Condition | Sensed Temperature | Fan State | PWM Value | Duty Cycle |
|---|---|---|---|---|
| Cool | 21 °C | OFF | 0 | 0% |
| Moderate | 26 °C | ON — Medium speed | 128 | ≈ 50% |
| High | 46 °C | ON — Full speed | 255 | 100% |

All three cases matched the expected control logic, confirmed via Serial Monitor output.

---

## 🎯 Objectives

- Sense ambient temperature in real time.
- Automatically control DC fan speed proportional to temperature using PWM.
- Eliminate manual fan adjustment and reduce power wastage at low temperatures.
- Validate circuit behavior across multiple temperature scenarios via simulation.

---

## 🚀 Applications

- Energy-efficient cooling for rooms, electronics enclosures, and server racks
- Automatic exhaust fan control in kitchens or bathrooms
- CPU/GPU cooling systems
- Greenhouse and incubator temperature regulation

---

## 🔮 Future Scope

- Add an LCD/OLED display to show live temperature and fan status.
- Use a DHT11/DHT22 sensor for combined temperature + humidity control.
- Add a MOSFET driver stage for higher-current fans.
- Integrate IoT (ESP8266/ESP32) for remote temperature monitoring.
- Implement smoother, continuous PWM scaling instead of fixed steps.

---

## 🛠️ Tools Used

- **Arduino IDE** — programming
- **Circuit Simulator** (e.g., Tinkercad) — design & testing
- **Arduino UNO R3** — hardware platform

---

## 📄 License

This project is for academic/educational purposes.
