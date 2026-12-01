---
document_id: "university_mechatronics_en:_index"
series_id: "university_mechatronics_en:_index"
series_part: 2
document_version: "1.1.1"
created: "2026-11-28"
updated: "2026-12-01"
title: "Course overview – Mechatronics"
author: "Stephan Kühn"
document_type: "Companion page"
project_name: "Learning Courses"
course: "Mechatronics"
language: "en"
group: "University"
study_level: "University · Bachelor"
study_role: "Course companion"
categories: ["Education/Learning Courses", "University/Mechatronics"]
keywords: ["Mechatronics", "University"]
website: "https://monowlith.com"
github: "https://github.com/Monowlith-com/learning-courses-university-mechatronics-en"
license: "CC BY-NC-SA 4.0 International"
---

# Course overview – Mechatronics {#kurseinstieg}

## Audience and prerequisites {#S1}

This university-level self-study course is for early-stage engineering students and learners with a technical background. It takes you from a system boundary to a verified positioning-axis model. You will use equations, block diagrams, measured quantities and simulation. Prerequisites are algebra, elementary calculus, Newtonian mechanics, simple circuits and some programming experience.

## Learning objectives and scope {#S2}

- Model mechanical, electrical and information interfaces with consistent units.
- Analyze a measurement chain, drive, controller and real-time execution against quantitative limits.
- Describe motions and robot joints geometrically, justify diagnostics and test a virtual axis against requirements.

30 modules with 130 lessons per language. M01–M10 introduce the virtual positioning axis; M11–M24 extend foundations and system design, M25–M29 provide master-level electives, and M30 is a reproducible research project. Every lesson contains a worked example, a teaching figure and self-check exercises.

## Modules and lessons {#S3}

### M1 – System design

Requirements, energy and signal paths, interfaces.

- [M1-L1 – System boundaries and paths](30-M01-L01.md)
- [M1-L2 – Requirements and evidence](30-M01-L02.md)
- [M1-L3 – Interfaces and error budgets](30-M01-L03.md)

### M2 – Mechanical dynamics

Forces, equivalent models, vibration.

- [M2-L1 – Free-body diagrams and motion balance](30-M02-L01.md)
- [M2-L2 – Gearing, lead screws and reflected inertia](30-M02-L02.md)
- [M2-L3 – Natural frequency and damping](30-M02-L03.md)

### M3 – Electronics and signal conditioning

Loading, RC, ADC inputs.

- [M3-L1 – Voltage dividers and input loading](30-M03-L01.md)
- [M3-L2 – RC filters, bandwidth and phase](30-M03-L02.md)
- [M3-L3 – Gain, offset and digitization](30-M03-L03.md)

### M4 – Sensors and measurement chains

Calibration, encoders, measurement uncertainty.

- [M4-L1 – Sensor response and calibration](30-M04-L01.md)
- [M4-L2 – Encoders and speed estimation](30-M04-L02.md)
- [M4-L3 – Uncertainty and decision limits](30-M04-L03.md)

### M5 – Actuation and drive sizing

Motor, power stage, thermal behavior.

- [M5-L1 – DC motors and load lines](30-M05-L01.md)
- [M5-L2 – PWM, power stages and current limiting](30-M05-L02.md)
- [M5-L3 – Duty cycles and thermal sizing](30-M05-L03.md)

### M6 – Feedback control and dynamic analysis

Transfer functions, stability, PI and windup.

- [M6-L1 – Transfer functions and stability](30-M06-L01.md)
- [M6-L2 – PI design for a speed axis](30-M06-L02.md)
- [M6-L3 – Saturation, windup and robustness](30-M06-L03.md)

### M7 – Embedded real-time systems

Sampling, execution times and states.

- [M7-L1 – Sampling and discrete filters](30-M07-L01.md)
- [M7-L2 – Periodic tasks and timing bounds](30-M07-L02.md)
- [M7-L3 – State machines and watchdogs](30-M07-L03.md)

### M8 – Automation and diagnostics

Sequencing, communication, fault models.

- [M8-L1 – Sequencing and PLC scans](30-M08-L01.md)
- [M8-L2 – Bus load, latency and data age](30-M08-L02.md)
- [M8-L3 – Failure modes, diagnostics and response](30-M08-L03.md)

### M9 – Motion and robotics

Trajectories, kinematics, Jacobian.

- [M9-L1 – Motion profiles and axis limits](30-M09-L01.md)
- [M9-L2 – Forward and inverse kinematics](30-M09-L02.md)
- [M9-L3 – Jacobians and singularities](30-M09-L03.md)

### M10 – Integration and verification

Identification, system testing, capstone.

- [M10-L1 – Parameter identification](30-M10-L01.md)
- [M10-L2 – Simulation, HIL and test matrices](30-M10-L02.md)
- [M10-L3 – Capstone: virtual positioning axis](30-M10-L03.md)

### M11 – Mechanical design and materials

Prerequisites: M02.

- [M11-L01 – Load cases and strength checks](30-M11-L01.md)
- [M11-L02 – Material selection and fatigue](30-M11-L02.md)
- [M11-L03 – Bearing arrangements and life](30-M11-L03.md)
- [M11-L04 – Tolerances, fits and clearance](30-M11-L04.md)
- [M11-L05 – Coupled assembly design](30-M11-L05.md)

### M12 – Electronics and digital interfaces

Prerequisites: M03, M04.

- [M12-L01 – Logic and state registers](30-M12-L01.md)
- [M12-L02 – ADCs/DACs and sampling errors](30-M12-L02.md)
- [M12-L03 – Digital interfaces and timing](30-M12-L03.md)
- [M12-L04 – Power drivers and protection concepts](30-M12-L04.md)
- [M12-L05 – Measurement board and interface testing](30-M12-L05.md)

### M13 – Signals, systems and frequency response

Prerequisites: M03, M06, M07.

- [M13-L01 – Convolution and impulse response](30-M13-L01.md)
- [M13-L02 – Fourier and Laplace representations](30-M13-L02.md)
- [M13-L03 – Bode diagram and resonance](30-M13-L03.md)
- [M13-L04 – Nyquist criterion and stability margins](30-M13-L04.md)
- [M13-L05 – Discretization and frequency warping](30-M13-L05.md)

### M14 – Electromechanical drives

Prerequisites: M05, M12, M13.

- [M14-L01 – BLDC and PMSM models](30-M14-L01.md)
- [M14-L02 – Stepper and reluctance drives](30-M14-L02.md)
- [M14-L03 – Cascaded current, speed and position control](30-M14-L03.md)
- [M14-L04 – Hydraulic and pneumatic actuation](30-M14-L04.md)
- [M14-L05 – Drive selection and energy balance](30-M14-L05.md)

### M15 – Embedded software engineering

Prerequisites: M07, M12.

- [M15-L01 – Interrupts, timers and DMA](30-M15-L01.md)
- [M15-L02 – Drivers and hardware interfaces](30-M15-L02.md)
- [M15-L03 – Concurrency and resources](30-M15-L03.md)
- [M15-L04 – Real-time scheduling and worst-case analysis](30-M15-L04.md)
- [M15-L05 – Unit, integration and timing tests](30-M15-L05.md)

### M16 – Systems integration and experimentation

Prerequisites: M01, M04, M10, M11, M15.

- [M16-L01 – Interface contracts and architecture alternatives](30-M16-L01.md)
- [M16-L02 – Experimental design and repeatability](30-M16-L02.md)
- [M16-L03 – Data acquisition and time base](30-M16-L03.md)
- [M16-L04 – Uncertainty propagation and model validation](30-M16-L04.md)
- [M16-L05 – Integration lab on a virtual test bench](30-M16-L05.md)

### M17 – Thermal and fluid dynamics of mechatronic systems

Prerequisites: M02, M05, M14.

- [M17-L01 – Energy and mass balances](30-M17-L01.md)
- [M17-L02 – Heat transfer and thermal networks](30-M17-L02.md)
- [M17-L03 – Pressure loss and pump characteristics](30-M17-L03.md)
- [M17-L04 – Compressibility and fluid dynamics](30-M17-L04.md)
- [M17-L05 – Coupled thermal-fluid test bench](30-M17-L05.md)

### M18 – Networked automation

Prerequisites: M08, M15, M16.

- [M18-L01 – PLC structure and modular function blocks](30-M18-L01.md)
- [M18-L02 – Industrial Ethernet and fieldbus concepts](30-M18-L02.md)
- [M18-L03 – OPC UA and semantic data models](30-M18-L03.md)
- [M18-L04 – SCADA and event logging](30-M18-L04.md)
- [M18-L05 – Virtual production cell with fault testing](30-M18-L05.md)

### M19 – Numerical mechanics and finite elements

Prerequisites: M02, M11, M13.

- [M19-L01 – Bar and beam elements](30-M19-L01.md)
- [M19-L02 – Assembly and boundary conditions](30-M19-L02.md)
- [M19-L03 – Mesh convergence and error](30-M19-L03.md)
- [M19-L04 – Modal analysis and model correlation](30-M19-L04.md)
- [M19-L05 – Actuator mount as a finite element case study](30-M19-L05.md)

### M20 – Introduction to micro-, opto- and biomechatronics

Prerequisites: M04, M11, M12.

- [M20-L01 – Scaling laws and microstructures](30-M20-L01.md)
- [M20-L02 – Optical displacement and force measurement](30-M20-L02.md)
- [M20-L03 – MEMS sensing principles](30-M20-L03.md)
- [M20-L04 – Biomechanical measurement models](30-M20-L04.md)
- [M20-L05 – Comparison of small mechatronic systems](30-M20-L05.md)

### M21 – Mathematical and engineering bridge

Prerequisites: M06, M10, M13, M16, M17.

- [M21-L01 – Diagnostic assessment and entry test](30-M21-L01.md)
- [M21-L02 – Linear algebra and eigenvalue models](30-M21-L02.md)
- [M21-L03 – Differential equations and numerical integration](30-M21-L03.md)
- [M21-L04 – Probability and estimation error](30-M21-L04.md)
- [M21-L05 – Reproducible model computation and transition test](30-M21-L05.md)

### M22 – Multivariable control and state estimation

Prerequisites: M13, M21.

- [M22-L01 – State models and linearization](30-M22-L01.md)
- [M22-L02 – Controllability and observability](30-M22-L02.md)
- [M22-L03 – State feedback and LQR](30-M22-L03.md)
- [M22-L04 – Luenberger observer and Kalman filter](30-M22-L04.md)
- [M22-L05 – Comparison of discrete multivariable controllers](30-M22-L05.md)

### M23 – Coupled dynamics and multibody systems

Prerequisites: M11, M19, M21.

- [M23-L01 – Lagrange and constraint equations](30-M23-L01.md)
- [M23-L02 – Multibody systems and joint forces](30-M23-L02.md)
- [M23-L03 – Flexible bodies and modal coupling](30-M23-L03.md)
- [M23-L04 – Numerical time integration and stiffness](30-M23-L04.md)
- [M23-L05 – Validation of a coupled axis model](30-M23-L05.md)

### M24 – Mechatronic systems design and optimisation

Prerequisites: M16, M21, M22, M23.

- [M24-L01 – Model-based system architecture](30-M24-L01.md)
- [M24-L02 – Cross-domain co-simulation](30-M24-L02.md)
- [M24-L03 – Parameter sensitivity and identifiability](30-M24-L03.md)
- [M24-L04 – Multi-objective optimisation and constraints](30-M24-L04.md)
- [M24-L05 – Robust design and trade-off evidence](30-M24-L05.md)

### M25 – Nonlinear and predictive control

Prerequisites: M22, M24.

- [M25-L01 – Equilibria and Lyapunov analysis](30-M25-L01.md)
- [M25-L02 – Gain scheduling and feedback linearization](30-M25-L02.md)
- [M25-L03 – Robust control and uncertainty models](30-M25-L03.md)
- [M25-L04 – Model predictive control with constraints](30-M25-L04.md)
- [M25-L05 – Controller comparison with model errors](30-M25-L05.md)

### M26 – Autonomous systems and advanced robotics

Prerequisites: M09, M22, M23.

- [M26-L01 – Robot dynamics and inverse dynamics](30-M26-L01.md)
- [M26-L02 – Force and impedance control](30-M26-L02.md)
- [M26-L03 – Sensor fusion and state estimation](30-M26-L03.md)
- [M26-L04 – Planning under uncertainty and collision bounds](30-M26-L04.md)
- [M26-L05 – Simulation of an autonomous manipulator](30-M26-L05.md)

### M27 – Dependability, EMC and condition monitoring

Prerequisites: M16, M18, M22.

- [M27-L01 – Reliability models and fault trees](30-M27-L01.md)
- [M27-L02 – Fault detection and residuals](30-M27-L02.md)
- [M27-L03 – Signal integrity and EMC coupling](30-M27-L03.md)
- [M27-L04 – Condition monitoring and false-alarm rates](30-M27-L04.md)
- [M27-L05 – Verification plan with fault injection](30-M27-L05.md)

### M28 – Adaptive structures and smart materials

Prerequisites: M19, M20, M22, M23.

- [M28-L01 – Piezoelectric coupling and equivalent models](30-M28-L01.md)
- [M28-L02 – Smart materials and hysteresis](30-M28-L02.md)
- [M28-L03 – Integrated sensor-actuator structures](30-M28-L03.md)
- [M28-L04 – Active vibration reduction](30-M28-L04.md)
- [M28-L05 – Design and validation of an adaptive structure](30-M28-L05.md)

### M29 – Advanced embedded and cyber-physical systems

Prerequisites: M15, M18, M21, M22.

- [M29-L01 – Distributed time bases and synchronization](30-M29-L01.md)
- [M29-L02 – Response-time analysis and scheduling with dependencies](30-M29-L02.md)
- [M29-L03 – Formal state models and invariants](30-M29-L03.md)
- [M29-L04 – Partitioning and fault-tolerant communication](30-M29-L04.md)
- [M29-L05 – Virtual distributed control loop under load](30-M29-L05.md)

### M30 – Reproducible mechatronics research project

Prerequisites: M22, M23, M24.

- [M30-L01 – Research question and test hypothesis](30-M30-L01.md)
- [M30-L02 – Reference model and synthetic dataset](30-M30-L02.md)
- [M30-L03 – Coupled simulation with baseline](30-M30-L03.md)
- [M30-L04 – Robustness and sensitivity study](30-M30-L04.md)
- [M30-L05 – Reproduction package and results report](30-M30-L05.md)

## Using this course {#S4}

Complete M01–M10 first, followed by the bachelor extensions M11–M20. M21–M24 combine laboratory work, modeling and design. M25–M29 are specialization profiles; M30 brings methods together in a reproducible project. See the [study path](50-Study-Path.md) and [sources](60-Sources.md).
