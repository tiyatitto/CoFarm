<p align="center">
  <img src="./img.png" alt="Project Banner" width="100%">
</p>

# [Co-Farm] 🎯

## Basic Details

### Team Name: [Ctrl+She]

### Team Members
- Member 1: [B Thamburu] - [Mar Athanasius College of Engineering]
- Member 2: [Tiya Titto] - [Mar Athanasius College of Engineering]

### Hosted Project Link
[mention your project hosted link here]

### Project Description
[CoFarm is an intelligent agriculture companion that combines IoT sensors and AI to help farmers monitor soil conditions in real time. It provides smart alerts, plant disease detection, and soil health analysis to improve crop productivity and decision-making.]

### The Problem statement
[Farmers often lack real-time access to accurate soil data and early disease detection tools, leading to poor crop management, reduced yield, and financial losses. Traditional farming methods rely heavily on manual observation and delayed lab reports, which are time-consuming and inefficient. There is a need for an affordable, intelligent system that provides instant soil monitoring, smart alerts, and AI-based crop health analysis to support data-driven farming decisions.]

### The Solution
[CoFarm provides an intelligent, IoT-based agriculture platform that monitors soil moisture, temperature, and humidity in real time using an ESP32 sensor module. The data is transmitted to a cloud database and displayed on a live dashboard with instant smart alerts for abnormal conditions.

Additionally, the platform integrates AI-powered crop disease detection and soil report analysis, enabling farmers to make faster, data-driven decisions to improve yield, reduce resource wastage, and enhance overall farm productivity.]

---

## Technical Details

### Technologies/Components Used

**For Software:**
- Languages used: [ JavaScript]
- Frameworks used: [React, Firebase]
- Libraries used: [Google Gemini Flash (AI Crop Disease Detection),OCR library (for Soil Report Analysis),Firebase SDK]
- Tools used: [ VS Code, Git,GitHub Docker,Firebase Realtime Database (RTDB)]

**For Hardware:**
- Main components: [ESP32 Dev Board,Soil Moisture Sensor]
- Specifications: [WiFi-enabled ESP32 microcontroller,Real-time soil moisture monitoring,Direct USB-powered setup]
- Specifications: [WiFi-enabled ESP32 microcontroller,Real-time soil moisture monitoring,Cloud data transmission via WiFi to Firebase RTDB]
- Tools required: [USB cable,Laptop,WiFi connection]

---

## Features

List the key features of your project:
- Feature 1: [Real-Time Soil Monitoring
Monitors soil moisture, temperature, and humidity in real time using ESP32 and displays live data through Firebase Realtime Database.]
- Feature 2: [Smart Alert System
Provides instant dashboard warnings and automatic email notifications when abnormal soil conditions are detected.]
- Feature 3: [Feature 3: AI-Powered Crop Doctor
Uses Google Gemini Flash to detect plant diseases and provide intelligent recommendations for treatment.]
- Feature 4: [Soil Report OCR Analysis
Extracts and analyzes soil report data using OCR technology to assess nutrient health and improve crop planning.]

---

## Implementation

### For Software:

#### Installation
```bash
[Installation commands - # Clone the repository
git clone https://github.com/your-username/cofarm.git


cd cofarm


npm install]
```

#### Run
```bash
[Run commands -npm run dev]
```

### For Hardware:

#### Components Required
[ESP32 Dev Board (WiFi-enabled microcontroller)

Soil Moisture Sensor

USB Cable (for power + programming)

Laptop with WiFi connection]

#### Circuit Setup
[Connect the VCC of Soil Moisture Sensor to 3.3V of ESP32.

Connect the GND of sensor to GND of ESP32.

Connect the Analog Output (AO) of sensor to an analog pin (e.g., GPIO 34) of ESP32.

Power the ESP32 using USB cable connected to laptop.

ESP32 transmits soil data via WiFi to Firebase RTDB.]

---


## Project Documentation

### For Software:

#### Screenshots (Add at least 3)

![Screenshot1](<img width="542" height="428" alt="ss1" src="https://github.com/user-attachments/assets/b2ef7045-c9d0-44d0-bd66-50c76bcafeb6" />)
*Home page*

![Screenshot2](<img width="378" height="396" alt="ss3" src="https://github.com/user-attachments/assets/a25939e2-8cfc-4f7b-9d6f-059e12f97ca4" />
)
*Login Page*

![Screenshot3](<img width="410" height="346" alt="ss4" src="https://github.com/user-attachments/assets/3f1bbc26-a3d1-43bb-b4ef-fb8a27968e7b" />)
*OTP verification*



![Screenshot4](<img width="956" height="406" alt="ss5" src="https://github.com/user-attachments/assets/9be78166-7389-4a15-bfb1-a52c8d55cccc" />)
*Crop Selection*


![Screenshot5](<img width="958" height="446" alt="ss6" src="https://github.com/user-attachments/assets/a1066cbc-13e1-4516-8e18-cc2fd7b3f7a5" />)
*Data Analysis*

![Screenshot6](<img width="919" height="441" alt="ss7" src="https://github.com/user-attachments/assets/732b697a-2411-4806-8a7a-2ce4ca40572d" />
)
*Purchase*


![Screenshot7](<img width="941" height="451" alt="ss8" src="https://github.com/user-attachments/assets/bd5419d7-076f-40eb-9666-7d2ba3e90f17" />)
*Community Page*

#### Diagrams

**System Architecture:**

![Architecture Diagram](---<img width="1536" height="1024" alt="ChatGPT Image Feb 28, 2026, 09_58_35 AM" src="https://github.com/user-attachments/assets/3c2bbf35-65d7-4f69-8314-f15eb38b2d10" />)
*Soil Moisture Sensor
Collects real-time soil data from the field.

ESP32 (WiFi-enabled Microcontroller)
Reads sensor values and transmits data via WiFi.

Firebase Realtime Database (RTDB)
Stores live sensor readings in the cloud.

React Web Application
Fetches and displays real-time data from Firebase.

AI Module (Google Gemini Flash)
Processes crop images for disease detection.

Alert System
Triggers dashboard warnings and email notifications when thresholds are exceeded.*

**Application Workflow:**

![Workflow](<img width="1536" height="1024" alt="de5650e9-23b6-40b1-bbc4-afc0775ede5f" src="https://github.com/user-attachments/assets/a16f9c98-e079-47a5-9045-b0ab780f1d4c" />
)
*The soil moisture sensor continuously measures soil condition.

ESP32 reads the data and sends it to Firebase via WiFi.

The web dashboard updates instantly with live readings.

If soil values cross predefined thresholds, a smart alert is triggered.

The user can upload crop images for AI-based disease detection.

The system analyzes the image and displays disease diagnosis with recommendations.*




### For Hardware:

#### Schematic & Circuit

![Circuit](Add your circuit diagram here)
*Soil Moisture Sensor VCC → 3.3V of ESP32

Soil Moisture Sensor GND → GND of ESP32

Soil Moisture Sensor AO (Analog Output) → GPIO 34 (Analog pin) of ESP32

ESP32 powered via USB cable connected to laptop

This setup enables real-time soil moisture reading and WiFi-based data transmission to Firebase RTDB.


Electrical schematic illustrating power and signal flow between ESP32 and Soil Moisture Sensor.

Schematic Explanation:

The ESP32 supplies regulated 3.3V power to the sensor.

The sensor outputs an analog voltage signal proportional to soil moisture level.

The ESP32’s ADC (Analog-to-Digital Converter) converts this signal into digital data.

The processed data is transmitted via WiFi to the cloud database.

This minimal hardware design ensures a low-cost, portable, and hackathon-ready prototype.

If you want, I can also generate a clean professional circuit diagram image (proper schematic style for judges) instead of placeholder text 🚀🌾*

![Schematic](Add your schematic diagram here)
*The ESP32 supplies regulated 3.3V power to the sensor.

The sensor outputs an analog voltage signal proportional to soil moisture level.

The ESP32’s ADC (Analog-to-Digital Converter) converts this signal into digital data.

The processed data is transmitted via WiFi to the cloud database.*

#### Build Photos

![Team](Add photo of your team here)

![Components](<img width="899"<img width="960" height="1280" alt="p2" src="https://github.com/user-attachments/assets/7d0c2cef-2e51-4ba9-bef1-c711bb5d4f8d" />
 height="1599" alt="p1" src="https://github.com/user-attachments/assets/851fd60f-d723-4c43-82a4-4e5a1ca3d3de" />
)
*List out all components shown*

![Build](Add photos of build process here)
*Explain the build steps*

![Final](--<img width="960" height="1280" alt="p2" src="https://github.com/user-attachments/assets/fda9d922-5b54-4ea4-8741-d99a5e433cc7" />)
*Explain the final build*

-


## Additional Documentation

### For Web Projects with Backend:

#### API Documentation

**Base URL:** `https://api.yourproject.com`

##### Endpoints

**GET /api/endpoint**
- **Description:** [Fetch latest soil moisture, temperature, and humidity readings.]
- **Parameters:**
  -{
  "moisture": 18,
  "temperature": 29,
  "humidity": 65,
  "timestamp": "2026-02-28T14:20:00"
}
- **Response:**
```json
{
  "status": "success",
  "data": {}
}
```

**POST /api/endpoint**
- **Description:** Upload crop image for AI-based disease detection.]
- **Request Body:**
```json
{
  "field1": "value1",
  "field2": "value2"
}
```
- **Response:**
```json
{
  "status": "success",
  "message": "Operation completed"
}
```

[Add more endpoints as needed...]

---

### For Mobile Apps:

#### App Flow Diagram

![App Flow](docs/app-flow.png)
*Explain the user flow through your application*

#### Installation Guide

**For Android (APK):**
1. Download the APK from [Release Link]
2. Enable "Install from Unknown Sources" in your device settings:
   - Go to Settings > Security
   - Enable "Unknown Sources"
3. Open the downloaded APK file
4. Follow the installation prompts
5. Open the app and enjoy!

**For iOS (IPA) - TestFlight:**
1. Download TestFlight from the App Store
2. Open this TestFlight link: [Your TestFlight Link]
3. Click "Install" or "Accept"
4. Wait for the app to install
5. Open the app from your home screen

**Building from Source:**
```bash
# For Android
flutter build apk
# or
./gradlew assembleDebug

# For iOS
flutter build ios
# or
xcodebuild -workspace App.xcworkspace -scheme App -configuration Debug
```

---

### For Hardware Projects:

#### Bill of Materials (BOM)

| Component | Quantity | Specifications | Price | Link/Source |
|-----------|----------|----------------|-------|-------------|
| Arduino Uno | 1 | ATmega328P, 16MHz | ₹450 | [Link] |
| LED | 5 | Red, 5mm, 20mA | ₹5 each | [Link] |
| Resistor | 5 | 220Ω, 1/4W | ₹1 each | [Link] |
| Breadboard | 1 | 830 points | ₹100 | [Link] |
| Jumper Wires | 20 | Male-to-Male | ₹50 | [Link] |
| [Add more...] | | | | |

**Total Estimated Cost:** ₹[Amount]

#### Assembly Instructions

**Step 1: Prepare Components**
Connect Soil Moisture Sensor

VCC → 3.3V

GND → GND

AO → GPIO 34
![Step 1](images/assembly-step1.jpg)
*Caption: All components laid out*

**Step 2: Build the Power Supply**
VCC → 3.3V

GND → GND

Data → GPIO 4

**Step 3: Add Components**
Open Arduino IDE

Select ESP32 board

Upload firmware

**Step 4: [Continue for all steps...]**

**Final Assembly:**
Enter WiFi SSID & Password

Confirm data appearing in Firebase

Final system is ready for real-time monitoring.

---

### For Scripts/CLI Tools:

#### Command Reference

**Basic Usage:**
```bash
python script.py [options] [arguments]
```

**Available Commands:**
- `command1 [args]` - Description of what command1 does
- `command2 [args]` - Description of what command2 does
- `command3 [args]` - Description of what command3 does

**Options:**
- `-h, --help` - Show help message and exit
- `-v, --verbose` - Enable verbose output
- `-o, --output FILE` - Specify output file path
- `-c, --config FILE` - Specify configuration file
- `--version` - Show version information

**Examples:**

```bash
# Example 1: Basic usage
python script.py input.txt

# Example 2: With verbose output
python script.py -v input.txt

# Example 3: Specify output file
python script.py -o output.txt input.txt

# Example 4: Using configuration
python script.py -c config.json --verbose input.txt
```

#### Demo Output

**Example 1: Basic Processing**

**Input:**
```
This is a sample input file
with multiple lines of text
for demonstration purposes
```

**Command:**
```bash
python script.py sample.txt
```

**Output:**
```
Processing: sample.txt
Lines processed: 3
Characters counted: 86
Status: Success
Output saved to: output.txt
```

**Example 2: Advanced Usage**

**Input:**
```json
{
  "name": "test",
  "value": 123
}
```

**Command:**
```bash
python script.py -v --format json data.json
```

**Output:**
```
[VERBOSE] Loading configuration...
[VERBOSE] Parsing JSON input...
[VERBOSE] Processing data...
{
  "status": "success",
  "processed": true,
  "result": {
    "name": "test",
    "value": 123,
    "timestamp": "2024-02-07T10:30:00"
  }
}
[VERBOSE] Operation completed in 0.23s
```

---

## Project Demo

### Video
[Add your demo video link here - YouTube, Google Drive, etc.]

*Explain what the video demonstrates - key features, user flow, technical highlights*

### Additional Demos
[Add any extra demo materials/links - Live site, APK download, online demo, etc.]

---

## AI Tools Used (ChatGPT)

If you used AI tools during development, document them here for transparency:

**Tool Used:** [ GitHub Copilot, v0.dev, Cursor, ChatGPT, Claude]

**Purpose:** [What you used it for]
- Example: "Generated boilerplate React components"
- Example: "Debugging assistance for async functions"
- Example: "Code review and optimization suggestions"

**Key Prompts Used:**
- "Create a REST API endpoint for user authentication"
- "Debug this async function that's causing race conditions"
- "Optimize this database query for better performance"

**Percentage of AI-generated code:** [Approximately X%]

**Human Contributions:**
- Architecture design and planning
- Custom business logic implementation
- Integration and testing
- UI/UX design decisions

*Note: Proper documentation of AI usage demonstrates transparency and earns bonus points in evaluation!*

---

## Team Contributions

- [B Thamburu]: [
Hardware integration, ESP32 programming, Firebase integration, backend logic]
- [Tiya Titto:]: [Frontend development (React), UI/UX design, AI integration, documentation.]

---

## License

This project is licensed under the [LICENSE_NAME] License - see the [LICENSE](LICENSE) file for details.

**Common License Options:**
- MIT License (Permissive, widely used)
- Apache 2.0 (Permissive with patent grant)
- GPL v3 (Copyleft, requires derivative works to be open source)

---

Made with ❤️ at TinkerHub
