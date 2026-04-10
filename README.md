# 🎙️ Xiaozhi AI Voice Assistant (v2 Edition)

An advanced AI-powered voice interaction system utilizing the **Xiaozhi Firmware (Version 2)**. This project transforms an ESP32 into a smart assistant capable of real-time voice-to-voice conversation, featuring a digital I2S audio pipeline and an OLED display for visual feedback.

<p align="center">
  <img src="images/project-main.jpg" alt="Xiaozhi AI Assistant" width="600"/>
</p>

## 🌟 Project Overview
This device integrates high-fidelity audio input and output with a visual interface. It captures voice via a MEMS microphone, sends it to the AI backend, and streams the response back through a speaker while displaying status, mood, or transcriptions on an OLED screen.

### 🚀 Key Features
- **Voice-to-Voice AI:** Low-latency interaction using Xiaozhi v2 firmware.
- **Visual Feedback:** SSD1306 OLED display for status updates and AI "emotions."
- **High-Fidelity Audio:** I2S protocol for noise-free digital audio capture and playback.
- **Dual Board Support:** Compatible with both ESP32 DevKitV1 and ESP32-S3.

---
Please preview the demo in videos attached 

## 🛠️ Hardware Specifications

| Component | Specification | Purpose |
|-----------|---------------|----------|
| **MCU** | ESP32 DevKitV1 / ESP32-S3 | System Brain & WiFi Connectivity |
| **Microphone**| INMP441 | I2S Digital MEMS Microphone |
| **Audio Amp** | MAX98357A | I2S Class D Amplifier |
| **Display** | SSD1306 OLED (128x64) | I2C Visual Interface |
| **Speaker** | 4$\Omega$ / 8$\Omega$ (3W) | Audio Output |
| **Firmware** | Xiaozhi v2 (.bin) | Voice Intelligence Logic |

---

## 🔌 Complete Wiring Diagram

### ⚠️ Important: I2S and I2C Configuration
This project uses two different communication protocols: **I2S** (for audio) and **I2C** (for the display).

#### Option A: ESP32 DevKitV1 (Standard)
| Module | Pin | ESP32 Pin | Note |
|---|---|---|---|
| **INMP441 (Mic)** | VDD $\rightarrow$ 3.3V | GND $\rightarrow$ GND | L/R $\rightarrow$ GND |
| | WS $\rightarrow$ GPIO 15 | SCK $\rightarrow$ GPIO 14 | SD $\rightarrow$ GPIO 32 |
| **MAX98357A (Amp)**| Vin $\rightarrow$ 5V | GND $\rightarrow$ GND | |
| | LRC $\rightarrow$ GPIO 25 | BCLK $\rightarrow$ GPIO 26 | DIN $\rightarrow$ GPIO 22 |
| **OLED (Display)** | VCC $\rightarrow$ 3.3V | GND $\rightarrow$ GND | |
| | SDA $\rightarrow$ GPIO 21 | SCL $\rightarrow$ GPIO 22* | *Check board map |

#### Option B: ESP32-S3 (Advanced)
| Module | Pin | ESP32-S3 Pin | Note |
|---|---|---|---|
| **INMP441 (Mic)** | VDD $\rightarrow$ 3.3V | GND $\rightarrow$ GND | L/R $\rightarrow$ GND |
| | WS $\rightarrow$ GPIO 41 | SCK $\rightarrow$ GPIO 39 | SD $\rightarrow$ GPIO 42 |
| **MAX98357A (Amp)**| Vin $\rightarrow$ 5V | GND $\rightarrow$ GND | |
| | LRC $\rightarrow$ GPIO 47 | BCLK $\rightarrow$ GPIO 40 | DIN $\rightarrow$ GPIO 21 |
| **OLED (Display)** | VCC $\rightarrow$ 3.3V | GND $\rightarrow$ GND | |
| | SDA $\rightarrow$ GPIO 8 | SCL $\rightarrow$ GPIO 9 | Standard S3 I2C |

---

## 🌐 Setup & Installation

### 1. Flashing the `.bin` Firmware
Since this project uses the **Xiaozhi v2 Binary**, you do not need the Arduino IDE for the main logic.

1. Open **Google Chrome** (Required for Web Serial API).
2. Navigate to the **Xiaozhi Web Flasher** tool.
3. Connect your ESP32 via USB.
4. Select the **Firmware v2 .bin** file from your local storage.
5. Select your board type (**DevKitV1** or **S3**) and click **Flash**.

### 2. WiFi & API Configuration
1. After flashing, power cycle the device.
2. Search for a WiFi network named `Xiaozhi-Setup` on your phone.
3. Connect and open `http://192.168.4.1` in your browser.
4. Enter your **WiFi SSID**, **Password**, and your **AI API Key**.
5. Save and restart the device.

---

## 🎮 How to Use
- **Wake Up:** Power the device; the OLED will display a "Connecting" or "Ready" animation.
- **Interaction:** Speak directly into the INMP441 microphone. 
- **Visuals:** The OLED screen will flicker or change icons based on whether the AI is **Listening**, **Thinking**, or **Speaking**.

## ⚠️ Troubleshooting

| Symptom | Cause | Solution |
|---|---|---|
| **OLED is Blank** | Incorrect I2C Address | Check if your OLED is `0x3C` or `0x3D`. |
| **Audio is Distorted**| Power Noise | Add a 100$\mu$F capacitor across the Amp's Vin and GND. |
| **Mic not picking up**| L/R Pin Floating | **CRITICAL:** Ensure INMP441 L/R pin is connected to GND. |
| **Boot Loop** | Power Supply | I2S Amps draw a lot of current; use a stable 5V 2A power source. |

---





![WhatsApp Image 2026-04-11 at 5 09 38 AM](https://github.com/user-attachments/assets/b54fec67-a147-4195-86e7-d43494e41ca3)

