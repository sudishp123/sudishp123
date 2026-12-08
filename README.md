## Sudhish Poojary | Robotics & Control

M.ScE @ UNB · Graduating April 2027

**Research:** Deep RL-augmented nonlinear model predictive control (NMPC) for collaborative 6-DOF robotic manipulation.

**Overview of Projects**

- 🦾 **Thesis: DRL-augmented NMPC:** Developing an NMPC framework for two collaborating robotic arms, targeting end-effector trajectory tracking under dynamic constraints. Implemented symbolic forward kinematics and a geometric Jacobian in CasADi, embedded directly into the NMPC cost function and solver chain. Designing a hierarchical architecture where an RL policy (Stable Baselines3) runs on a slower timescale to adaptively tune NMPC cost weights.

- ✋ **Vision-based robot arm teleoperation:** Building a teleoperation system that maps real-time camera hand pose to commands for a physical robotic arm. MediaPipe hand landmarks translate wrist pose and finger gestures into end-effector motion and gripper control.

- 🔥 **High-temperature torsion testing machine:** Designed and built a hot-rolling simulator for the UNB Alloy Research Lab. Implemented closed-loop stepper motor speed control on an STM32 with quadrature encoder feedback for precise strain-rate regulation, plus a Python GUI for real-time DAQ with live stress–strain output.

- 🤖 **Competition fuel transporter robot:** Designed and programmed a dual-mechanism robot (vacuum intake + claw) with UART-based FlySky RC control in C; placed 2nd of 8 teams in a live robotics competition.

**Stack:** `Python` · `C` · `ROS2` · `CasADi` · `Stable Baselines3` · `PyTorch` · `Gymnasium` · `MuJoCo` · `MediaPipe` · `STM32` · `MATLAB`

[Website](https://sudhishpoojary.com) · [LinkedIn](https://linkedin.com/in/sudhish-poojary) · [Email](mailto:sudishp123@gmail.com)

---

## 🦾 Robotics and Control Projects

### DRL-Augmented NMPC for Collaborative Manipulation (Thesis)

→ Repository is private for now; code will be released when it is made public.

**Python · CasADi · Nonlinear MPC · Stable Baselines3** My M.ScE thesis at UNB (Sep 2025 – present). A control framework for **two collaborating robotic arms** that combines **nonlinear model predictive control** with **deep reinforcement learning**. The NMPC handles constrained end-effector trajectory tracking, while an RL policy running on a slower timescale learns to retune the controller as conditions change.

**Highlights**

- Implemented **symbolic forward kinematics** and a **geometric Jacobian** in CasADi and embedded them directly into the NMPC cost function and solver chain
- Formulated end-effector trajectory tracking for two arms under **dynamic constraints**
- Designing a **hierarchical architecture** where a Stable Baselines3 policy adaptively tunes the NMPC cost weights instead of fixing them by hand

**Stack**

`Python` `CasADi` `Stable Baselines3` `PyTorch` `Gymnasium`

### Vision-Based Robot Arm Teleoperation

→ In progress (Dec 2026 – present); repository coming soon.

**Python · MediaPipe · Computer Vision** A teleoperation system that lets an operator drive a **physical robotic arm with their bare hand**. A camera tracks the operator's hand in real time, and its pose and gestures are mapped to arm motion, with no gloves, markers or controllers.

**Highlights**

- Extracts **hand landmarks in real time** from a camera feed with MediaPipe hand tracking
- Maps **wrist pose to end-effector motion** of the arm
- Maps **finger gestures to gripper control** (open / close)

**Stack**

`Python` `MediaPipe`

### High-Temperature Torsion Testing Machine

→ [STM32 firmware repo](https://github.com/sudishp123/Torsion_Machine_Firmware)

**STM32F103 · C (HAL) · Stepper control · Python GUI** A hot-rolling simulator built for the **UNB Alloy Research Lab** (Sep 2024 – Jul 2025). The machine twists heated metal specimens at a controlled **strain rate** while measuring torque, so researchers can study how alloys deform during hot rolling. I designed the mechanism and wrote the firmware and the PC-side GUI.

**Highlights**

- Closed-loop **stepper motor speed control** using timer-generated step pulses, with a **quadrature encoder** (hardware timer encoder mode) for feedback and precise strain-rate regulation
- Converted the user's test parameters (strain rate, strain, gauge length and diameter) sent from the GUI into **motor step counts and pulse frequencies** on the microcontroller
- **Torque measurement** from a strain-gauge torque sensor through an instrumentation amplifier, sampled with **ADC + DMA**, tared at startup, calibrated, and smoothed with moving-average and **EMA filtering**
- **Interrupt/DMA-driven UART** link between the STM32 and a **Python GUI** for real-time DAQ, giving live control of strain rate and temperature with stress–strain output
- Firmware built with STM32CubeMX, CMake and the ARM GCC toolchain

**Stack**

`C` `STM32 HAL` `STM32CubeMX` `CMake` `Python` `Autodesk Inventor`

### Competition Fuel Transporter Robot

**C · MPLAB X IDE · Autodesk Fusion · 3D printing** A competition robot (Sep 2024 – Jan 2025) that combines two pickup mechanisms and is driven by an RC transmitter. It **placed 2nd out of 8 teams** in a live robotics competition.

**Highlights**

- Designed a **dual-mechanism** robot: a **vacuum intake** plus a **claw**
- Programmed the robot in C and integrated a **FlySky RC controller over UART**
- Designed parts in Autodesk Fusion and fabricated them with **3D printing**

**Stack**

`C` `MPLAB X IDE` `Autodesk Fusion` `3D Printing`

## 📚 Other Repositories

→ [RL_HuggingFace](https://github.com/sudishp123/RL_HuggingFace): deep RL coursework from the Hugging Face course

→ [Course_IBM_DLRL](https://github.com/sudishp123/Course_IBM_DLRL): IBM Deep Learning and Reinforcement Learning course code

→ [CS6735_final_project](https://github.com/sudishp123/CS6735_final_project): CS 6735 final project

→ [Smart_Box](https://github.com/sudishp123/Smart_Box): code for the Smart Box project

→ [PL-Predictor](https://github.com/sudishp123/PL-Predictor): predicting Premier League matches with machine learning
