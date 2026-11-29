# IoT Based Biometric Attendance System

Automated cloud-connected biometric attendance system built for **EEE 416 (Microprocessor and Embedded Systems Laboratory)** at **BUET**. Using an **ESP8266 NodeMCU**, an **R305 Fingerprint Sensor**, and a **16x2 I2C LCD Display**, the system records attendance (`Date`, `Time`, `Name`, `Student ID`) directly into **Google Sheets** via the **PushingBox API**.

**Full Project Report:** [Project Report (PDF)](./Project%20pdf.pdf)

---

## Overview & Stack

| Aspect | Details |
| :--- | :--- |
| **Workflow** | Fingerprint scan -> ESP8266 verification -> LCD status -> PushingBox API -> Google Sheets |
| **Key Features** | Duplicate attendance prevention, live LCD prompts, cloud attendance tracking, low-cost prototype |
| **Hardware** | ESP8266 NodeMCU, R305 Fingerprint Sensor, 16x2 Alphanumeric LCD + I2C Module |
| **Cloud & API** | Google Sheets + PushingBox API |

---

## Visuals

| Circuit & Hardware | System Output |
| :---: | :---: |
| ![Circuit Diagram](./circuit.PNG) | ![Hardware Setup](./hardware.PNG) |
| ![RESULTS 1](./results_1.PNG) | ![RESULTS 2](./results_2.PNG) |

---

## Prototype Cost Summary

| Component | Cost (BDT) |
| :--- | ---: |
| ESP8266 NodeMCU Module | 150 |
| R305 Fingerprint Sensor | 2,300 |
| 16x2 LCD + I2C Module | 250 |
| Breadboard | 80 |
| Jumper Wires | 20 |
| **Total** | **2,800 Tk** |

---

## Team — 

**Rony Barman** — Google Sheets setup & hardware assembly

**Md. Moinul Islam** — Firmware programming, coding & hardware support

**Khandoker Saad bin Kalam** — Concept proposal, planning, sourcing & report preparation

