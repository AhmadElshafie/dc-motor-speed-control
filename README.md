# dc-motor-speed-control
Real-time closed-loop speed control system for a DC geared motor, built on the ATmega16 microcontroller. The system measures motor RPM using an optical shaft encoder and adjusts PWM output to maintain a target speed.
 
## Overview
 
- **MCU:** ATmega16 (AVR)
- **Feedback sensor:** IR photoelectric encoder + 20-slot encoder disk
- **Motor driver:** L298N H-bridge
- **Load:** DC geared motor with wheel (mechanical load)
- **Firmware:** mikroC PRO for AVR
## How It Works
 
1. The encoder disk is mounted on the motor shaft. As it spins, the IR sensor generates a pulse each time a slot passes.
2. Pulses are captured via an external interrupt (INT0) on the ATmega16.
3. A timer is used to count pulses over a fixed time window and calculate RPM.
4. The measured RPM is compared to a target setpoint, and a control loop adjusts the PWM duty cycle sent to the L298N driver to correct the speed.
5. The L298N drives the DC motor, enabling both speed and direction control.
## Hardware
 
| Component | Purpose |
|---|---|
| ATmega16 (AMIT Learning trainer board) | Main controller |
| IR Photoelectric Encoder Sensor | Detects encoder disk slots |
| 20-Slot Encoder Disk | Generates pulses proportional to rotation |
| DC Geared Motor (dual shaft) | Actuator under control |
| L298N Motor Driver Module | PWM-based motor drive (H-bridge) |
| Wheel | Mechanical load on motor shaft |
 
## Status
 
🚧 Repository initialized — code, circuit diagram, and documentation to be added.
 
## Roadmap
 
- [ ] Add schematic / wiring diagram
- [ ] Upload embedded C source (mikroC)
- [ ] Add RPM calculation and PID control logic
- [ ] Add demo video / test results
