# Sudhish Poojary

**Mechanical engineer building robots that plan, learn, and move.**

M.ScE candidate at the University of New Brunswick (graduating August 2027), working where optimal control meets reinforcement learning.

💼 [LinkedIn](https://linkedin.com/in/sudhish-poojary) · ✉️ [Email](mailto:sudishp123@gmail.com)

> 🔬 **Research focus:** deep RL-augmented nonlinear model predictive control (NMPC) for collaborative 6-DOF robotic manipulation.

## 🧭 At a glance

<div align="center">

| Project | What it is | When |
|---|---|---|
| 🦾 [DRL-augmented NMPC](#drl-augmented-nmpc-for-collaborative-manipulation) | Thesis: RL that tunes an MPC controller for two collaborating arms | Sep 2025 – now |
| ✋ [Hand-pose teleoperation](#vision-based-robot-arm-teleoperation) | Drive a real robot arm with your bare hand through a camera | Dec 2026 – now |
| ⚙️ [Torsion testing machine](#high-temperature-torsion-testing-machine) | STM32-controlled hot-rolling simulator for an alloy research lab | Sep 2024 – Jul 2025 |
| 🏁 [Fuel transporter robot](#competition-fuel-transporter-robot) | Dual-mechanism competition robot, 2nd of 8 teams | Sep 2024 – Jan 2025 |

</div>

## 🧰 Toolbox

<div align="center">

| Area | Tools |
|---|---|
| 🎛️ Control & robotics | `ROS2` `Model predictive control` `CasADi` |
| 🧠 Learning & vision | `Stable Baselines3` `PyTorch` `Gymnasium` `scikit-learn` `MediaPipe` |
| 💻 Languages | `Python` `C` `C++` `MATLAB` |
| 🔌 Embedded | `STM32 HAL` `STM32CubeMX` `MPLAB X` |
| 🖥️ Simulation & design | `MuJoCo` `Gazebo` `MATLAB/Simulink` `SolidWorks` `Fusion` `Inventor` |

</div>

---

## 🛠️ Projects

### DRL-Augmented NMPC for Collaborative Manipulation
🎓 *M.ScE thesis · Sep 2025 – present · code private for now*

Model predictive control is great at respecting constraints, but its cost weights are usually hand-tuned and fixed. My thesis lets a **reinforcement learning policy retune those weights on the fly**, so two collaborating robotic arms can track end-effector trajectories under **dynamic constraints** without manual re-tuning.

**What I built**
- **Symbolic forward kinematics** and a **geometric Jacobian** in CasADi, embedded directly into the NMPC cost function and solver chain
- End-effector trajectory tracking for **two arms working together**
- A **two-timescale architecture**: the NMPC runs fast, while a Stable Baselines3 policy runs slower and adjusts the NMPC cost weights

**Built with:** `Python` `CasADi` `Stable Baselines3` `PyTorch` `Gymnasium`

### Vision-Based Robot Arm Teleoperation
🚧 *Side project · Dec 2026 – present · repo coming soon*

Point a camera at your hand and the **physical robot arm follows**: no gloves, markers, or joysticks. The goal is an intuitive, low-cost way to teleoperate a manipulator.

**What I built**
- **Real-time hand landmark tracking** from a camera feed with MediaPipe
- **Wrist pose → end-effector motion** mapping for the arm
- **Finger gestures → gripper control** (open / close)

**Built with:** `Python` `MediaPipe`

### High-Temperature Torsion Testing Machine
🔬 *Built for the UNB Alloy Research Lab · Sep 2024 – Jul 2025 · [firmware on GitHub](https://github.com/sudishp123/Torsion_Machine_Firmware)*

A hot-rolling simulator that **twists heated metal specimens at a controlled strain rate** while measuring torque, so researchers can study how alloys deform during hot rolling. I designed the machine and wrote both the STM32 firmware and the PC-side GUI.

**What I built**
- **Closed-loop stepper speed control** with timer-generated step pulses and **quadrature encoder** feedback for precise strain-rate regulation
- Conversion of the test parameters entered in the GUI (strain rate, strain, gauge length and diameter) into **step counts and pulse frequencies**
- **Torque sensing** from a strain-gauge sensor through an instrumentation amplifier: **ADC + DMA** sampling, tare at startup, calibration, and moving-average + **EMA filtering**
- An **interrupt/DMA-driven UART** link to a **Python GUI** for real-time DAQ, with strain-rate and temperature control and live stress–strain output

**Built with:** `C` `STM32 HAL` `STM32CubeMX` `CMake` `Python` `Autodesk Inventor`

### Competition Fuel Transporter Robot
🏆 *Team competition · Sep 2024 – Jan 2025 ·* 🥈 *2nd of 8 teams · [firmware on GitHub](https://github.com/sudishp123/Fuel_Transporter_Project)*

A competition robot with **two pickup mechanisms**, a vacuum intake and a claw, driven live by an RC transmitter.

<p align="center">
  <img src="https://github.com/sudishp123/Fuel_Transporter_Project/raw/main/media/demo.gif" width="220" alt="The robot vacuums a fuel cell into its container, then the claw and servo arm set the container on the platform">
</p>

**What I built**
- Firmware in C on a dsPIC33 with a **FlySky RC controller over UART (iBUS)**
- **Joystick-to-drive mixing**: converts stick input to magnitude and angle and drives both motor sides through PWM
- **Mechanism control** from the transmitter's switches and knobs: a two-servo arm, a two-servo claw, the vacuum impeller, and a vacuum gate that **opens automatically when a proximity sensor detects a fuel cell**

**Credits:** built with **Derek Clement**, who designed and built the **vacuum-based intake system**, the **chassis**, and the other **3D-printed parts**.

**Built with:** `C` `MPLAB X IDE` `Autodesk Fusion` `3D Printing`

---

## 📂 More on my GitHub

<div align="center">

| Repo | About |
|---|---|
| [ReliefF_Feature_Selection](https://github.com/sudishp123/ReliefF_Feature_Selection) | Does ReliefF feature selection help? 5 classifiers on 16 datasets with nested 10-fold CV (CS 6735) |
| [RL_HuggingFace](https://github.com/sudishp123/RL_HuggingFace) | Deep RL coursework from the Hugging Face course |
| [Course_IBM_DLRL](https://github.com/sudishp123/Course_IBM_DLRL) | IBM Deep Learning and Reinforcement Learning course code |
| [Smart_Box](https://github.com/sudishp123/Smart_Box) | Code for the Smart Box project |
| [PL-Predictor](https://github.com/sudishp123/PL-Predictor) | Predicting Premier League matches with machine learning |

</div>
