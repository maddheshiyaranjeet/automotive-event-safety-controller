# automotive-event-safety-controller
An event-driven embedded safety controller implementing non-blocking state machines for battery protection. Includes fault detection, relay control, warning alerts, recovery management, and stable protection logic without using delay()


# Event-Driven Automotive Safety Protection Kernel

An automotive-grade **event-driven safety protection controller** for the **ESP32**, built using a **fully non-blocking architecture**. The system continuously monitors battery cell voltage, detects abnormal operating conditions, and safely controls relay protection, audible alarms, LED indicators, and LCD status messages—all without using `delay()` in the runtime logic.   

This project demonstrates embedded software design using **finite state machines (FSMs)**, **millis()-based scheduling**, and **event-driven programming**, making it suitable as a portfolio project for automotive and embedded systems engineering.

---

## Features

* Fully event-driven, non-blocking architecture
* `millis()`-based task scheduling
* Finite State Machine (FSM) implementation
* Battery cell voltage monitoring
* Undervoltage detection
* Overvoltage detection
* Rapid voltage fluctuation (dV/dt) detection
* Sensor anomaly detection
* Relay cutoff protection
* Anti-relay chatter protection
* Audible buzzer alerts
* LCD warning messages
* LED system status indication
* Automatic recovery logic
* Cooldown period after recovery
* Manual alarm acknowledge button
* Stable fault latching and recovery

---

## System Architecture

```
                  +-------------------+
                  | Voltage Sensors   |
                  +---------+---------+
                            |
                            v
                 +----------------------+
                 | Sensor Sampling Task |
                 +----------+-----------+
                            |
                            v
               +-------------------------+
               | Fault Detection Engine  |
               +----------+--------------+
                          |
              +-----------+-----------+
              |                       |
         No Fault                 Fault Detected
              |                       |
              v                       v
      Monitoring State        Warning State
                                      |
                             Fault persists?
                                      |
                                      v
                               Fault State
                                      |
                              Recovery Timer
                                      |
                                      v
                              Cooldown State
                                      |
                                      v
                            Monitoring State
```

---

## Hardware Components

| Component                           | Quantity    |
| ----------------------------------- | ----------- |
| ESP32 Development Board             | 1           |
| 16×2 I2C LCD                        | 1           |
| Single Channel Relay Module         | 1           |
| Active Buzzer                       | 1           |
| Green LED                           | 1           |
| Red LED                             | 1           |
| Push Button                         | 1           |
| Potentiometers (Voltage Simulation) | 2           |
| Breadboard                          | 1           |
| Jumper Wires                        | As required |

---

## Pin Configuration

| ESP32 Pin | Function              |
| --------- | --------------------- |
| GPIO34    | Cell Voltage Sensor 1 |
| GPIO35    | Cell Voltage Sensor 2 |
| GPIO26    | Relay Control         |
| GPIO27    | Buzzer                |
| GPIO25    | Green Status LED      |
| GPIO33    | Red Fault LED         |
| GPIO32    | Acknowledge Button    |

---

## Protection Logic

The controller continuously monitors the battery voltage and checks for the following conditions:

### Undervoltage

```
Voltage < 3.00V
```

Action:

* Warning generated
* Relay disconnected
* Buzzer activated
* LCD displays warning

---

### Overvoltage

```
Voltage > 4.25V
```

Action:

* Relay disconnected
* Alarm activated
* Fault latched

---

### Rapid Voltage Fluctuation

```
|Current Voltage - Previous Voltage| > 0.35V
```

Action:

* Voltage instability detected
* Warning generated
* Relay protection activated

---

### Sensor Anomaly

Triggered when sensor values are unrealistic:

* ADC near 0V
* ADC near maximum reference voltage

Action:

* Fault state entered
* Relay disconnected
* LCD warning shown

---

## State Machine

```
              +-------------+
              | Monitoring  |
              +-------------+
                     |
             Fault Detected
                     |
                     v
              +-------------+
              |  Warning    |
              +-------------+
                     |
           Fault persists after
             debounce interval
                     |
                     v
              +-------------+
              |   Fault     |
              +-------------+
                     |
        Stable recovery period
                     |
                     v
              +-------------+
              | Cooldown    |
              +-------------+
                     |
             Cooldown complete
                     |
                     v
              Monitoring
```

---

## Non-Blocking Scheduler

Every subsystem runs independently using `millis()` timers.

| Task                    | Interval |
| ----------------------- | -------- |
| Sensor Sampling         | 100 ms   |
| Fault Debounce          | 300 ms   |
| Relay Anti-Chatter Lock | 3000 ms  |
| Buzzer Toggle           | 250 ms   |
| LCD Refresh             | 500 ms   |
| Recovery Hold           | 5000 ms  |
| Cooldown                | 2000 ms  |

No runtime `delay()` calls are used.

---

## Fault Recovery

A fault is cleared only when:

* Voltage returns to a safe range
* The system remains stable for 5 seconds
* Cooldown period completes
* Relay reconnects safely
* Monitoring resumes

This prevents relay oscillation and unstable recovery.

---

## Project Structure

```
Event-Driven-Automotive-Safety-Kernel
│
├── src/
│   └── SafetyKernel.ino
│
├── images/
│   └── wiring_diagram.png
│
├── README.md
└── LICENSE
```

---

## Wiring Diagram

Add your circuit image to:

```
images/wiring_diagram.png
```

Then include it using:

```markdown
## Wiring Diagram

![Circuit Diagram](images/wiring_diagram.png)
```

---

## Serial Monitor

Example output:

```
Voltage: 3.82 V
State: MONITORING

Voltage: 2.95 V
Fault: UNDERVOLTAGE

Relay OFF
Buzzer ON

Recovery Started

Cooldown

Monitoring Restored
```

---

## Libraries Used

* Wire.h
* LiquidCrystal_I2C.h

Install the LCD library through the Arduino Library Manager if it is not already available.

---

## Learning Outcomes

This project demonstrates:

* Event-driven embedded programming
* Automotive safety controller design
* Finite State Machines (FSM)
* Non-blocking software architecture
* Real-time fault detection
* Embedded timing using `millis()`
* Relay protection strategies
* Fault latching and recovery mechanisms
* Hardware abstraction and modular programming

---

## Future Improvements

* CAN Bus communication
* EEPROM fault logging
* SD card event recording
* Wi-Fi dashboard
* MQTT integration
* Battery State of Charge (SOC) estimation
* Multi-cell battery monitoring
* Temperature monitoring
* Watchdog timer support
* FreeRTOS task implementation

---

## License

This project is released under the **MIT License**.

---

## Author

**Your Name**

Embedded Systems Developer

ESP32 • Arduino • Automotive Embedded Systems • Event-Driven Programming • Finite State Machines
