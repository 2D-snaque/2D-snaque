# Hi, I'm Rafel Milvin Thattil

EEE undergrad at VIT Vellore 2029 | Power electronics, instrumentation, mixed-signal design|
Member of the [RoverX team](https://www.teamroverx.com/), where I design and validate the electronics of the Rover.

Looking for: Internships and learning opportunities 
Contact: rafelmilvinthattil@gmail.com

---

## Team experience

**RoverX Junior (VIT Vellore): Electrical Subsystem Member**
- Hands-on bench debugging of rover electronics: Motor Drivers, Servo Motors
- Designed the overcurrent/overvoltage protection board for the team (see below)

## Projects

### 1. [Overcurrent Protection PCB](https://github.com/2D-snaque/overcurrent-protection/blob/main/README.md)
Designed in KiCad, simulated in LTspice. Detects overcurrent with an inline current sensor and trips using a discrete analog control circuit (op-amp + BJT logic).
**What I learned:** Handling high power, working with SMD components, BJT biasing and Design for Manufacturing
**Status:** Simulated, bench testing pending

### 2. [PID Control of a SEPIC Converter](https://github.com/2D-snaque/pid-control-sepic-converter)
Simulated the converter in MATLAB and LTspice. Compared Ziegler-Nichols closed-loop tuning against MATLAB's plant identification and tuning tools.
**What I learned:** State Space analysis and linearization of DC DC converters. Watching how the different control gains affected the plant gave me an intuition as to how it works
**Status:** Simulation only

### 3. Signal Generator
555 timer square wave shaped into sine and triangle outputs using filtering.
**What I learned:** This was my first project that was just a simulation. I learned a whole lot about signal integrity, how loading effects the circuit and signal buffering. 
**Status:** Working prototype, higher-fidelity version being planned

### Planned
- DC clamp meter (Hall-effect sensing, signal conditioning)
- DC Buck Converter with custom compensation 

## Skills

**Tools:** KiCad, LTspice, MATLAB/Simulink, STM32Cube suite
**Areas:** Analog circuit design, PCB design, converter simulation, control basics
**Embedded:** Bare-metal programming on ATmega328P (registers, timers, PWM)

<!-- Do not list a skill you could not explain in an interview. -->
