**README.md** 

**Internship Domain**: Embedded Systems \& Internet of Things (IoT) — Sumerix Global 

**Microcontroller**: Arduino Nano (ATmega328P) 

**Simulation Platform**: Wokwi Simulator 

### **Project Overview:** 

### **Smart Home Environment Monitoring System (Task 1)**

The **Smart Home Environment Monitoring System** is an embedded hardware and simulation project developed on an **Arduino Nano (ATmega328P)** using **Embedded C/C++** and tested in the **Wokwi Simulator** as part of **Task 1** of the Embedded Systems \& Internet of Things (IoT) Internship.

The system is designed to continuously monitor indoor environmental and safety parameters in real time, alert occupants during hazardous or abnormal conditions, and preserve historical sensor records for long-term inspection and AI/LLM-assisted diagnostics.

#### **Core Architecture \& Capabilities**

- **Multi-Sensor Data Acquisition:** Interfaces four distinct environmental sensors—**DHT22** (temperature and humidity), **LDR** (ambient light intensity), **HC-SR04** (ultrasonic proximity/distance), and **PIR** (human motion detection)—using digital GPIO, One-Wire timing, and 10-bit ADC channels.
- **Real-Time Local Display \& Threshold Alerts:** Displays live readings on a **$16\\times2$ I2C LCD** and evaluates values against predefined safety thresholds (Temperature \> 35.0 °C, Distance \< 25 cm, or Motion == HIGH). When an abnormal condition occurs, the system switches from a Green status LED to a Red alert LED and activates a $1\\text{ kHz}$ PWM piezo buzzer alarm.
- **Non-Volatile Date-Stamped Storage:** Integrates a **DS1307 Real-Time Clock (RTC)** over the shared I2C bus with the Arduino Nano's internal **EEPROM** to permanently log timestamped environmental records (YYYY-MM-DD HH:MM:SS), allowing historical logs to be retrieved (READ) or cleared (CLEAR) anytime via the Serial Monitor.
- **LLM-Ready Structured Telemetry:** Streams live sensor readings over UART (9600 baud) in structured **JSON** format ({"time":...,"temp":...,"alert":...}), enabling seamless PC logging and automated anomaly analysis using Large Language Models (LLMs).

**2. Hardware Components \& Pin Connections**

The system is built around an **Arduino Nano (ATmega328P)** microcontroller operating at 5V logic, interfacing four environmental sensors, an I2C display, a Real-Time Clock (RTC) module, and audio-visual alert actuators.

**Master Pinout \& Wiring Table** 

| **Component** | **Module Pin** | **Arduino Nano Pin** | **Interface / Protocol** | **Functional Role** |
| --- | --- | --- | --- | --- |
| **DHT22 Sensor** | VCC / GND / SDA | 5V / GND / **D9** | Digital (One-Wire) | Measures ambient temperature (°C) and relative humidity (%) |
| **Pull-Up Resistor ($10\\,\\text{k}\\Omega$)** | Leg 1 / Leg 2 | **D9** / 5V | Passive Pull-Up | Stabilizes the DHT22 data line to prevent NaN read errors |
| **HC-SR04 Ultrasonic** | VCC / GND / TRIG / ECHO | 5V / GND / **D3** / **D4** | Digital GPIO (Pulse) | Measures object proximity and distance in centimeters (cm) |
| **PIR Motion Sensor** | VCC / GND / OUT | 5V / GND / **D5** | Digital Input | Detects human movement (HIGH = motion, LOW = idle) |
| **LDR Light Module** | VCC / GND / AO | 5V / GND / **A0** | Analog Input (ADC) | Reads ambient light intensity across a 10-bit scale (0–1023) |
| **$16\\times2$ I2C LCD** | VCC / GND / SDA / SCL | 5V / GND / **A4** / **A5** | I2C Bus (0x27) | Displays real-time temperature, humidity, light, and distance |
| **DS1307 RTC Module** | 5V / GND / SDA / SCL | 5V / GND / **A4** / **A5** | I2C Bus (0x68) | Tracks live date and time (YYYY-MM-DD HH:MM:SS) for EEPROM logs |
| **Green Status LED** | Anode (+) / Cathode (-) | **D6** / GND | Digital Output | Illuminates continuously when all sensor readings are within safe limits |
| **Red Alert LED** | Anode (+) / Cathode (-) | **D7** / GND | Digital Output | Illuminates immediately when any threshold limit is breached |
| **Piezo Buzzer** | Positive (+) / Negative (-) | **D10** / GND | Hardware PWM (tone()) | Emits a $1000\\text{ Hz}$ audible alarm during abnormal or hazardous states |

#### Power \& Bus Architecture Notes

- **Shared I2C Bus (A4 \& A5):** Both the **16**x**12 LCD** (0x27)and **DS1307 RTC** (0x68) share the Arduino Nano's hardware I2C lines (SDA on A4, SCL on A5) without address conflict.
- **Common Power Rails (5V \& GND):** All sensors, display modules, and indicators operate on a common 5V DC rail and shared ground (GND) supplied by the Arduino Nano.
- **Hardware Timer Assignment (D10):** The piezo buzzer is assigned to digital pin D10 (Timer1 PWM) so tone() can generate a clean 1kHz square-wave audio signal without interfering with DHT22 One-Wire timing on D9.

**3. Key Features**

The **Smart Home Environment Monitoring System** integrates real-time sensing, local edge intelligence, persistent storage, and AI-ready telemetry into a unified Embedded C/C++ firmware architecture:

- **Multi-Parameter Environmental Sensing:** Continuously acquires real-time data across four distinct domains—temperature (°C) and relative humidity (%) via **DHT22**, ambient light intensity (0–1023) via **LDR**, ultrasonic proximity (cm) via **HC-SR04**, and human motion (HIGH/LOW) via **PIR**.
- **Automated Threshold \& Safety Alert Engine:** Evaluates every sensor reading against configurable safety limits (Temperature \> 35.0 °C, Distance \< 25 cm, or Motion == HIGH). Any breach immediately switches the status indicator from Green (D6) to Red (D7) and triggers a 1000 Hz hardware PWM tone alarm on the piezo buzzer (D10).
- **Real-Time 16** x **2 I2C LCD Dashboard:** Displays live temperature, humidity, light intensity, and distance values locally over the shared I2C bus (0x27), providing instant visibility without requiring a connected PC.
- **Non-Volatile Date-Stamped EEPROM Logging:** Pairs a **DS1307 Real-Time Clock (0x68)** with the Arduino Nano's internal **EEPROM** using a compact EnvLog data structure. The system automatically records timestamped entries (YYYY-MM-DD HH:MM:SS) every 10 seconds—and instantaneously whenever an alert triggers—storing up to 60 historical records across power cycles.
- **Interactive Serial Command Retrieval:** Supports real-time UART user commands (9600 baud) so historical logs can be inspected or managed at any time:
    - **READ:** Exports all stored date-stamped EEPROM records to the Serial Monitor in clean CSV format (DateTime,Temp(C),Hum(%),Light,Dist(cm),Motion,Status).
    - **CLEAR:** Safely resets the stored log counter in EEPROM to start a fresh logging session.
- **LLM-Ready JSON Telemetry Stream:** Formats live sensor readings using memory-safe AVR conversion (dtostrf()) and streams structured JSON packets ({"time":...,"temp":...,"hum":...,"light":...,"dist":...,"motion":...,"alert":...}) every 2 seconds over UART, allowing direct ingestion into Large Language Models (LLMs) for automated trend analysis and anomaly diagnostics.
- **Modular \& Task-2 Scalable Firmware:** Built with dedicated, reusable functions (readDateTime(), readUltrasonicCM(), saveRecordToEEPROM(), printAllStoredLogs()) so the core sensing and alert engine can easily migrate to an **ESP32** with Wi-Fi, MQTT, and Cloud IoT dashboards in Task 2.

**PROJECT SOURCE:** 

**WOKWI SIMILATION LINK :**  [**https://wokwi.com/projects/482835693699086337**](https://wokwi.com/projects/482835693699086337) 
