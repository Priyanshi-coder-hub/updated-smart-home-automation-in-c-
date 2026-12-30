
# 🏠 SmartHome Pro – Smart Home Automation & Energy Management System

## 📌 Project Overview

SmartHome Pro is an advanced, menu-driven Smart Home Automation and Energy Management System developed using the C programming language.

The project simulates a smart home environment where users can control different household appliances, monitor their operating status, calculate estimated electricity consumption, and generate energy reports.

It also includes password-based authentication, appliance settings, electricity tariff management, and energy-saving recommendations.

## 🎯 Project Objectives

- To apply C programming concepts to a real-world inspired problem.
- To simulate smart home appliance management.
- To provide basic password-based access control.
- To monitor appliance status and settings.
- To estimate electricity consumption and monthly bills.
- To encourage energy-efficient usage through recommendations.

## ⚙️ Key Features

### 1. Password Authentication
- Password-protected system access.
- Maximum three login attempts.
- Access denied after three incorrect attempts.

### 2. Smart Appliance Control
- Turn ON/OFF the light.
- Turn ON/OFF the fan.
- Turn ON/OFF the air conditioner.
- Turn ON/OFF the television.

### 3. Fan Speed Control
- Adjustable fan speed from 1 to 5.
- Fan speed is included in energy consumption calculations.

### 4. AC Temperature Control
- Adjustable temperature from 16°C to 30°C.
- Displays the selected temperature in device status.

### 5. Device Status Monitoring
- Displays the current status of all appliances.
- Shows fan speed and AC temperature when applicable.

### 6. Electricity Consumption Calculator
- Calculates estimated hourly electricity consumption.
- Estimates daily energy consumption.
- Estimates monthly energy consumption.

### 7. Home Energy Report
- Displays active and inactive appliances.
- Tracks appliance switch-on counts during the current session.
- Calculates hourly, daily and monthly electricity usage.
- Estimates the monthly electricity bill.

### 8. Electricity Tariff Management
- Allows users to set a custom electricity rate.
- Recalculates the estimated monthly bill using the updated tariff.

### 9. Energy-Saving Recommendations
- Suggests suitable AC temperature settings.
- Recommends reducing fan speed when possible.
- Encourages switching OFF unused appliances.

### 10. Input Validation
- Validates integer inputs.
- Checks permitted input ranges.
- Handles invalid menu selections and incorrect values.

## 💻 Technologies Used

- Programming Language: C
- Compiler: GCC
- Interface: Console-Based
- Header Files:
  - stdio.h
  - stdlib.h
  - string.h
  - ctype.h

## 🧠 C Programming Concepts Used

- Variables and Data Types
- Functions
- Pointers
- Call by Address
- Conditional Statements
- Switch-Case
- While Loop
- String Handling
- Standard Library Functions
- Arithmetic Operations
- Input Validation
- Preprocessor Directives and Macros

## ⚡ Electricity Consumption Calculation

The system uses assumed appliance power ratings to estimate electricity consumption.

| Appliance | Assumed Power |
|---|---:|
| Light | 0.100 kW |
| Fan | 0.075 kW |
| Air Conditioner | 1.500 kW |
| Television | 0.100 kW |

### Formulas

**Hourly Energy Consumption:**

Sum of the power consumption of all active appliances.

**Daily Energy Consumption:**

Hourly Consumption × 24

**Monthly Energy Consumption:**

Daily Consumption × 30

**Estimated Monthly Electricity Bill:**

Monthly Consumption × Electricity Tariff

**Note:** These are estimated calculations based on assumed power ratings. Actual electricity usage depends on appliance specifications and operating conditions. The daily and monthly estimates assume the current settings remain unchanged throughout the calculation period.

## 🔐 Default Login Credentials

- Password: `1234`
- Maximum Login Attempts: 3

**Note:** The password is hardcoded for demonstration purposes and is not suitable for real-world security.

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/SmartHome-Automation-C.git
```

### Step 2: Open the Project Folder

```bash
cd SmartHome-Automation-C
```

### Step 3: Compile the C Program

```bash
gcc SmartHome.c -o SmartHome
```

### Step 4: Run the Program

For Linux/macOS:

```bash
./SmartHome
```

For Windows:

```bash
SmartHome.exe
```

## 📷 Project Screenshots

The following screenshots can be added to demonstrate the working of the application:

1. Password Authentication
2. Main Menu
3. Device Control
4. Fan Speed and AC Temperature Settings
5. Device Status
6. Electricity Consumption
7. Home Energy Report
8. Electricity Tariff Management
9. Energy-Saving Recommendations

Add your screenshots in a folder named `screenshots` and display them here.

Example:

```markdown
![Main Menu](screenshots/main-menu.png)

![Device Status](screenshots/device-status.png)

![Energy Report](screenshots/energy-report.png)
```

## 🔮 Future Improvements

- Integration with real IoT devices and sensors.
- Real-time electricity consumption monitoring.
- File handling to save energy reports.
- User-defined appliance power ratings.
- Multiple user authentication.
- Graphical user interface.
- Automatic appliance scheduling.
- Advanced energy optimization.

## 👩‍💻 Developer

**Priyanshi Khandelwal**

BTech – Computer Science and Engineering (AI & ML)

## 📂 Project Information

- Project Name: SmartHome Pro
- Project Category: C Programming
- Project Level: Intermediate
- Application Type: Console-Based Simulation
- Purpose: Academic and Personal Learning Project

---

⭐ If you find this project interesting, consider giving this repository a star!

**Learning, Building and Improving Through Code! 🚀**
