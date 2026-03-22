# Smart Adaptive Traffic Light System 🚦

## Description

This project is a **Smart Adaptive Traffic Light System** developed using Arduino and IR sensors.
It dynamically controls traffic signals based on real-time vehicle detection instead of fixed timers.

The system uses **IR sensors to detect vehicle density** and adjusts signal timing accordingly, reducing congestion and improving traffic flow.

---

## Objective

* To design an intelligent traffic control system
* To reduce waiting time at signals
* To optimize traffic flow using real-time data
* To implement embedded systems using Arduino

---

## Components Used

* Arduino Uno
* IR Sensors (Obstacle Sensors)
* LEDs (Red, Yellow, Green)
* Resistors
* Buzzer
* I2C LCD Display
* Transistor (for switching)
* Power Supply

---

## Circuit Diagram

![Image](https://images.theengineeringprojects.com/image/main/2021/12/54.jpg)

![Image](https://hackster.imgix.net/uploads/attachments/1482164/project_hub_v5uOS9RCxP.png?auto=compress%2Cformat\&fit=max\&h=555\&w=740)

![Image](https://abacasstorageaccnt.blob.core.windows.net/cirkit/13c17b14-67e8-4a9e-b2f1-ea2be1723e47.png)

![Image](https://www.researchgate.net/publication/345357619/figure/fig5/AS%3A954747423047680%401604640932186/Simulation-circuit-of-self-adaptive-traffic-signal-system-Connections-of-IR-sensors-and.png)

The circuit consists of:

* **Arduino Uno** → Acts as the main controller
* **IR Sensors** → Detect vehicles in each lane
* **LEDs** → Represent traffic signals
* **LCD Display** → Shows signal status
* **Buzzer** → Provides alert indication
* **Transistor** → Used for switching

---

## Working Principle

1. IR sensors detect the presence of vehicles in each lane
2. Sensor data is sent to Arduino
3. Arduino processes the data using programmed logic
4. The lane with more vehicles gets **longer green signal**
5. Other lanes remain red until their turn
6. LCD displays current signal status
7. Buzzer indicates signal change

As mentioned in the project report , the system improves traffic efficiency by dynamically adjusting signal timings based on vehicle density.

---

## Implementation Process

### Step 1: Circuit Design

* Designed the circuit in Proteus software
* Connected Arduino with IR sensors, LEDs, LCD, and buzzer

### Step 2: Simulation

* Simulated the circuit in Proteus
* Verified working of sensors and signal switching

### Step 3: Code Development

* Arduino code written for:

  * Sensor input reading
  * Traffic signal logic
  * LCD display updates

### Step 4: HEX File Generation

* Code compiled to generate `blink.ino.hex`
* HEX file used in Proteus for simulation

### Step 5: Hardware Implementation

* Built the circuit on breadboard
* Connected Arduino, sensors, LEDs, and LCD

### Step 6: Testing

* Tested with object detection (vehicles simulation)
* Verified adaptive signal switching

---

## How to Run the Project

### For Simulation (Proteus)

1. Open the Proteus project
2. Load the HEX file:

   * Select Arduino
   * Upload `blink.ino.hex`
3. Run simulation
4. Change sensor input to simulate traffic

---

### For Hardware

1. Upload Arduino code using Arduino IDE
2. Connect components as per circuit
3. Power the Arduino
4. Place objects near IR sensors
5. Observe signal changes

---

## Features

* Real-time traffic control
* Adaptive signal timing
* LCD display for status
* Buzzer alert system
* Cost-effective design
* Easy to expand

---

## Results

The system successfully:

* Detected vehicle presence using IR sensors
* Adjusted signal timing dynamically
* Reduced unnecessary waiting time
* Displayed real-time updates on LCD

As shown in the hardware results (report pages 15–16) , the prototype worked correctly with LED transitions and sensor detection.

---

## Advantages

* Reduces traffic congestion
* Saves fuel and time
* Improves road efficiency
* Low-cost implementation
* Suitable for smart cities

---

## Applications

* Traffic intersections
* Smart city systems
* Emergency vehicle routing
* Toll systems
* College and research projects

---

## Learning Outcomes

* Understanding of Arduino programming
* Working with sensors and actuators
* Circuit design using Proteus
* Embedded system development
* Real-time system implementation

---

## Future Scope

* AI-based traffic prediction
* Camera-based vehicle detection
* IoT integration
* Mobile app control
* Emergency vehicle priority system

---

## Conclusion

This project demonstrates how a traditional traffic system can be improved using embedded systems and real-time data.
The Smart Adaptive Traffic Light System is an efficient, scalable, and practical solution for modern traffic management.

---
