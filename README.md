# ESP32 + LM386 Dual-Track ESPHome Audio Synth

A web-controlled, dual-channel RTTTL melody player and live tone generator built with an **ESP32-D**, an **LM386** audio amplifier, and **ESPHome Web UI v3**.

By driving two independent hardware PWM timers (`GPIO 25` for Lead and `GPIO 26` for Bass) into a passive resistor mixer, voltage divider, and low-pass filter, this setup plays synchronized 2-track chiptune harmonies, custom RTTTL strings, alerts, and continuous test tones through a single 4Ω speaker—standalone over Wi-Fi or integrated into Home Assistant.

## Preview

### ESPHome Web UI v3
![ESPHome Web UI v3](docs/web-ui.png)

### Breadboard Build
| View 1 | View 2 |
| :---: | :---: |
| ![Breadboard Build 1](docs/breadboard-1.png) | ![Breadboard Build 2](docs/breadboard-2.png) |

---

## Features

- **Dual-Track RTTTL Playback:** Independent `ledc` channels (`channel: 0` on `GPIO 25`, `channel: 2` on `GPIO 26`) allow synchronized Lead + Bass playback without timer conflicts.
- **Dynamic 2-Track Toggle:** Switch between full **Lead + Bass** harmony and **Lead-only** playback directly from the web interface.
- **Built-in Song Presets:** Includes 2-track arrangements (*Jingle Bells*, *Tetris*, *Take On Me*, *Carol of the Bells*) and 1-track classics (*Mission Impossible*, *Nokia Ringtone*, *Ride of the Valkyries*).
- **Custom RTTTL Input:** Paste any Lead (and optional Bass) RTTTL string directly into the browser and play it immediately without reflashing.
- **Live Tone Generator:** Real-time frequency sweep (`100–4000 Hz`) and software volume (`1–50%`) sliders for speaker and circuit testing.
- **Organized ESPHome Web UI v3:** Cleanly grouped into *Fixed Templates*, *Custom & Quick Alerts*, and *Live Tone Generator*.

---

## Schematic & Wiring

### KiCad Schematic
![KiCad Schematic](docs/schematic.svg)
*[Open zoomable PDF schematic](docs/schematic.pdf)*

### Pin-by-Pin Connection Table

| From | To | Component / Notes |
| :--- | :--- | :--- |
| **ESP32 `5V` (VIN)** | **LM386 Pin 6 (`Vs`)** | Power supply |
| **ESP32 `GND`** | **LM386 Pin 4 (`GND`)** | Common ground |
| **ESP32 `GND`** | **LM386 Pin 2 (`-` Input)** | Ties inverting input to ground |
| **LM386 Pin 6 (`Vs`)** | **LM386 Pin 4 (`GND`)** | **100µF cap** (`+` leg to Pin 6, `-` leg to Pin 4) |
| **ESP32 `GPIO 25`** | **Breadboard Mix Row** | Through **10kΩ resistor #1** (Lead) |
| **ESP32 `GPIO 26`** | **Breadboard Mix Row** | Through **10kΩ resistor #2** (Bass) |
| **Breadboard Mix Row** | **LM386 Pin 3 (`+` Input)** | Through **1µF cap** (`+` leg to Mix Row, `-` leg to Pin 3) |
| **LM386 Pin 3 (`+` Input)** | **GND** | **1kΩ resistor** in parallel with **0.22µF cap** (`+` leg to Pin 3, `-` leg to GND) |
| **LM386 Pin 5 (`Vout`)** | **Speaker `+`** | Through **470µF cap** (`+` leg to Pin 5, `-` leg to Speaker `+`) |
| **Speaker `-`** | **GND** | Return to common ground |
| **LM386 Pins 1, 7, 8** | *Unconnected* | Leaves amp at default 20× gain to minimize distortion |

> **Voltage Divider & Optional Hardware Volume Knob:**
> This build uses a fixed **10kΩ / 1kΩ voltage divider** to attenuate the ESP32's 3.3V PWM signal so it does not overdrive the LM386 input. If you want a physical volume knob, you can replace the fixed **1kΩ resistor** with a **1kΩ potentiometer** (connect the `1µF` `-` leg to Outer Pin 1, the middle wiper pin to LM386 Pin 3, and Outer Pin 3 to GND).

> **Polarity & Safety Notes:**
> * Never connect `GPIO 25` and `GPIO 26` directly together without the two `10kΩ` mixer resistors.
> * Always keep the **470µF** capacitor between Pin 5 and the speaker—connecting a 4Ω speaker directly to Pin 5 passes DC current and can damage the speaker or LM386.
> * Double-check electrolytic capacitor polarity (`+` leg on Pin 6 for the `100µF` cap, `+` leg on Pin 5 for the `470µF` cap, and `+` leg on Pin 3 for the `0.22µF` cap).

---

## Bill of Materials (BOM)

| Component | Value / Spec | Qty | Purpose |
| :--- | :--- | :---: | :--- |
| **Microcontroller** | ESP32-D DevKit (`esp32dev`) | 1 | Wi-Fi, Web UI, dual-channel PWM audio generation |
| **Audio Amplifier** | LM386 (DIP-8) | 1 | 20× default gain audio amplification |
| **Speaker** | 4Ω 3W | 1 | Audio output |
| **Mixer Resistors** | 10kΩ | 2 | Safely mixes `GPIO 25` and `GPIO 26` without shorting pins |
| **Attenuation Resistor** | 1kΩ *(or 1kΩ Potentiometer)* | 1 | Forms a fixed voltage divider at Pin 3 to prevent clipping (optional pot adds volume control) |
| **Input Capacitor** | 1µF | 1 | DC-blocking capacitor between mixer and LM386 Pin 3 |
| **Smoothing Capacitor** | 0.22µF (Electrolytic) | 1 | Low-pass filter at Pin 3 to soften harsh PWM square waves |
| **Output Capacitor** | 470µF (Electrolytic) | 1 | Mandatory DC-blocking cap to protect the 4Ω speaker |
| **Power Filter Capacitor** | 100µF (Electrolytic) | 1 | Stabilizes the 5V rail during loud bass notes |
| **Prototyping** | Breadboard & Jumper Wires | 1 set | Circuit assembly |

---

## Setup & Flashing

### Prerequisites
- **Hardware:** An ESP32-D DevKit connected via a **data-capable** USB cable (charge-only cables will not detect the board).
- **USB Drivers (Windows/macOS):** Install the **CP210x** or **CH340** USB-to-UART driver if your computer does not assign a COM/serial port to the ESP32.
- **Software (pick one):**
  - **ESPHome CLI:** Python 3.10+ with ESPHome installed (`pip install esphome`).
  - **Home Assistant:** The official **ESPHome Device Builder** add-on.

---

### Option A: Flash via ESPHome CLI (Recommended for Local Setup)

#### 1. Clone the Repository

    git clone https://github.com/Kapotaz/esp32-lm386-esphome-synth.git
    cd esp32-lm386-esphome-synth/esphome

#### 2. Configure Your Secrets
Copy the example secrets file:

    cp secrets.yaml.example secrets.yaml

Generate a 32-byte base64 encryption key (Linux/macOS/Git Bash):

    openssl rand -base64 32

Open `secrets.yaml` and fill in your details:

    wifi_ssid: "YOUR_WIFI_SSID"
    wifi_password: "YOUR_WIFI_PASSWORD"
    api_encryption_key: "PASTE_YOUR_32_BYTE_BASE64_KEY"
    fallback_ap_password: "YOUR_FALLBACK_PASSWORD"

#### 3. Compile and Flash
Connect the ESP32 via USB and run:

    esphome run esp32d-audio.yaml

Select your USB serial port when prompted.
- **Linux users:** If you get a permission error on `/dev/ttyUSB0`, add your user to the `dialout` group (`sudo usermod -aG dialout $USER`) and log back in.
- **Stuck on `Connecting...`?** Hold the **`BOOT`** button on the ESP32 until flashing starts, then release it.

---

### Option B: Flash via Home Assistant (ESPHome Dashboard)

1. Open the **ESPHome** dashboard in Home Assistant and click **+ New Device → Continue**.
2. Name it `esp32d`, select **ESP32**, and click **Skip** when asked to install immediately.
3. Click **Edit** on the new device, replace its contents with [`esphome/esp32d-audio.yaml`](esphome/esp32d-audio.yaml), and make sure your **Secrets** (top-right corner of the ESPHome dashboard) include `wifi_ssid`, `wifi_password`, `api_encryption_key`, and `fallback_ap_password`.
4. Click **Save → Install** and choose **Plug into this computer** (Web Serial) or **Plug into the computer running ESPHome Dashboard** for the first flash. Future updates can be done wirelessly (OTA).

---

### 4. Access the Web UI & Home Assistant
- **Standalone Web UI:** Check the ESPHome logs for the device's IP address and open `http://<esp32-ip>` (or `http://esp32d.local`) in your browser.
- **Home Assistant:** Once connected to Wi-Fi, Home Assistant will auto-discover **Esp32D** under **Settings → Devices & Services**. Click **Configure** and enter your `api_encryption_key`.

---

## License

This project is licensed under the [MIT License](LICENSE).
