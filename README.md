# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | TARUN.V | **Reg. No.:** | 26019083|
|---|---|---|---|
| **Date:** | 4/12/2026 | **Batch / Section:** | 260DJ088 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line 

<img width="1599" height="1128" alt="WhatsApp Image 2026-12-04 at 9 17 35 PM" src="https://github.com/user-attachments/assets/2d62dfd6-498d-43c1-bf01-2c0e8cb42918" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1326" height="1152" alt="WhatsApp Image 2026-12-04 at 9 17 35 PM (1)" src="https://github.com/user-attachments/assets/0b0cf775-8fbd-493f-be8c-cd2e534de177" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1130" height="680" alt="Screenshot 2026-12-04 195251" src="https://github.com/user-attachments/assets/b7534447-c62d-480f-928d-47e21ea07051" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1107" height="601" alt="Screenshot 2026-12-04 195305" src="https://github.com/user-attachments/assets/ad1b469d-8989-4df6-a0a3-d51543f39776" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 100 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |5 |2.50 |
| 2 |7 |3.50 |
| 3 |10 |5.0 |
| 4 |15 |6.26 |
| 5 |17 |6.28 |
| 6 |20 |6.29 |
| 7 |25 |6.31 |
| 8 |30 |6.33 |

### B. Load regulation (Vin =18 V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |50 |6.0 |
| 2 |75 |6.27 |
| 3 |100 |6.28 |
| 4 |150 |6.29 |
| 5 |175 |6.30 |
| 6 |200 |6.30 |
| 7 |250 |6.30 |
| 8 |300 |6.30 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1482" height="1152" alt="WhatsApp Image 2026-12-04 at 9 22 13 PM" src="https://github.com/user-attachments/assets/02522c7b-33c2-4dfa-961f-9d0260c5097f" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1464" height="1142" alt="WhatsApp Image 2026-12-04 at 9 22 13 PM (1)" src="https://github.com/user-attachments/assets/79e6b925-4e7a-420e-8c40-9eab449869c0" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
