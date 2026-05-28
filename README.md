# Vertical Parking System using RFID Access Control

![Vertical Parking System](Project_Details/Vertical_Parking_System_Circuit_Diagram.png)

An Arduino-based smart vertical parking system with RFID authentication, automated vehicle lifting mechanism, slot detection, and LCD display interface.

The project simulates an automated multi-level parking solution capable of:

* 🚗 Vehicle slot management
* 🪪 RFID access verification
* 🔄 Automated parking rotation
* 📟 LCD status display
* 🚦 Parking availability monitoring
* ⚙ Motorized parking platform control

---

# 🚀 Project Overview

This project demonstrates a compact prototype of a smart vertical parking system designed to optimize parking space using a motorized rotational mechanism.

The system integrates:

* RFID verification
* Slot availability detection
* Automated motor control
* LCD user feedback
* Push-button interaction

The parking mechanism rotates vertically to position the desired parking slot for vehicle entry or retrieval.

---

# ✨ Features

## 🪪 RFID Authentication System

Users can access the parking system using RFID cards/tags.

---

## 🔄 Vertical Rotation Mechanism

The system automatically rotates the parking platform to:

* Store vehicles
* Retrieve vehicles
* Align selected parking slots

---

## 🚗 Multi-Slot Parking Management

Supports multiple parking positions with occupancy monitoring.

---

## 📟 LCD Display Interface

The LCD provides:

* Slot availability
* User prompts
* RFID status
* Parking information

---

## 🚦 Parking Slot Detection

Sensors monitor parking slot occupancy in real time.

---

## 🔘 Manual Control Button

Allows manual interaction and parking system operation.

---

## ⚙ Automated Motor Control

Motorized lifting/rotation mechanism controlled through relay systems.

---

# 🛠 Hardware Used

| Component            | Purpose                   |
| -------------------- | ------------------------- |
| Arduino UNO          | Main controller           |
| RC522 RFID Reader    | User authentication       |
| 16x2 LCD with I2C    | Display interface         |
| Relay Module         | Motor switching           |
| DC Motor             | Vertical parking rotation |
| IR / Parking Sensors | Slot detection            |
| Push Button          | User interaction          |
| Power Supply         | System power              |

---

# 📂 Project Structure

| File                          | Description                |
| ----------------------------- | -------------------------- |
| `Vertical_Parking_System.ino` | Main parking system logic  |
| `button(2).ino`               | Button handling            |
| `display(5).ino`              | LCD display functions      |
| `rfid(1).ino`                 | RFID verification          |
| `rotation.ino`                | Parking rotation mechanism |
| `sensor.ino`                  | Parking slot sensing       |

---

# 🧠 System Architecture

```text id="q7n2xk"
RFID VERIFICATION
        ↓
SLOT CHECKING
        ↓
PARKING ROTATION CONTROL
        ↓
VEHICLE STORAGE / RETRIEVAL
        ↓
LCD STATUS UPDATE
```

---

# 🖼 Project Diagrams

## Circuit Diagram

![Circuit Diagram](Project_Details/Vertical_Parking_System_Circuit_Diagram.png)

---

## PCB Layout

![PCB Layout](Project_Details/Vertical_Parking_System_PCB.png)

---

## Schematic Diagram

![Schematic Diagram](Project_Details/Vertical_Parking_System_Schematic_Diagram.png)

---

# ⚙ Working Principle

## Step 1 — RFID Verification

User scans RFID card/tag.

The system verifies:

* Authorized access
* Parking availability

---

## Step 2 — Slot Detection

Parking sensors determine:

* Empty slots
* Occupied slots

---

## Step 3 — Rotation Mechanism

The parking structure rotates automatically to:

* Align requested parking slot
* Prepare for vehicle storage/retrieval

---

## Step 4 — LCD Feedback

LCD displays:

* Parking slot number
* Access status
* Available spaces
* Operation progress

---

# 📟 LCD Interface Features

The display can show:

* Available slots
* Welcome messages
* RFID access confirmation
* Parking instructions
* Parking full alerts

---

# 🪪 RFID Authentication Flow

```text id="g4m9tv"
RFID CARD SCAN
        ↓
USER AUTHENTICATION
        ↓
SLOT ASSIGNMENT
        ↓
ROTATION ACTIVATION
```

---

# 🚗 Parking Rotation Mechanism

The motorized platform:

* Rotates parking levels vertically
* Aligns selected slot
* Stops automatically at target position

This simulates real-world automated parking systems.

---

# 🚦 Parking Slot Monitoring

Sensors continuously monitor:

* Vehicle presence
* Empty slots
* Parking availability

The system updates slot information dynamically.

---

# 🚀 How To Run

## 1️⃣ Install Required Libraries

Install:

* MFRC522 library
* LiquidCrystal_I2C library

through Arduino IDE Library Manager.

---

## 2️⃣ Upload Firmware

Upload:

```text id="r3m6zv"
Vertical_Parking_System.ino
```

along with supporting files.

---

## 3️⃣ Connect Hardware

Assemble:

* RFID module
* LCD
* Relay
* Motor
* Sensors

according to the circuit diagram.

---

## 4️⃣ Power The System

Turn on the Arduino and motor power supply.

---

## 5️⃣ Use RFID Access

Scan RFID card to:

* Access parking
* Rotate system
* Manage parking slots

---

# ⚡ Advantages

✅ Space Optimization
✅ Automated Parking Operation
✅ RFID Security
✅ Real-Time Slot Monitoring
✅ Expandable Architecture
✅ Low-Cost Prototype

---

# 🎯 Applications

Useful for:

* Smart parking systems
* Robotics projects
* Embedded systems learning
* IoT parking research
* STEM education
* Automation demonstrations

---

# 🔮 Future Improvements

Possible upgrades:

* ESP32 cloud connectivity
* Mobile app integration
* QR payment system
* Camera-based vehicle detection
* Automatic billing
* IoT dashboard
* Voice announcements
* Smart reservation system
* Multi-floor expansion

---

# 🎓 Educational Value

This project is excellent for learning:

* RFID systems
* Motor control
* Smart automation
* Parking management logic
* Embedded systems
* LCD interfacing
* Sensor integration

---

# 📁 Suggested Repository Structure

```text id="m8w2kp"
images/
├── Vertical_Parking_System_Circuit_Diagram.png
├── Vertical_Parking_System_PCB.png
├── Vertical_Parking_System_Schematic_Diagram.png
├── parking_demo.jpg
├── rotation_mechanism.jpg
└── hardware_setup.jpg
```

---

# ⚠ Disclaimer

This project is intended for:

* Educational purposes
* Prototype development
* Automation learning
* Research and demonstrations

---

# 👨‍💻 Author

Developed by **Fazle Elahi Tonmoy**

Areas of interest:

* Robotics
* Smart Automation
* Embedded Systems
* IoT
* Intelligent Infrastructure

---

# 📄 License

MIT License

```text id="f7p2rx"
MIT License © 2026 Fazle Elahi Tonmoy
```
