# Hi, I'm Sudhish Poojary 👋

M.ScE candidate in Mechanical Engineering at the University of New Brunswick, working on robotic manipulation. My thesis combines deep reinforcement learning with nonlinear model predictive control (NMPC) for 6-DOF robot arms.

[Website](https://sudhishpoojary.com) · [LinkedIn](https://linkedin.com/in/sudhish-poojary) · [Email](mailto:sudishp123@gmail.com)

- **Robotics & control:** ROS2, NMPC, CasADi, kinematics & dynamics
- **ML & vision:** deep RL, RLlib, PyTorch, Gymnasium, MediaPipe
- **Languages & embedded:** Python, C, MATLAB, STM32
- **Simulation & CAD:** MuJoCo, Gazebo, Simulink, SolidWorks, Fusion, Inventor

## Thesis research

### DRL-Augmented Model Predictive Control for Robotic Manipulation · *Sep 2025 – Present*
`Python` `CasADi` `RLlib`

A control framework for two collaborating robotic arms, targeting end-effector trajectory tracking under dynamic constraints.
- Symbolic forward kinematics and a geometric Jacobian in CasADi, embedded directly into the NMPC cost function and solver chain.
- Hierarchical architecture where an RL policy (RLlib) runs on a slower timescale to adaptively tune NMPC cost weights.
- *Code will be released when the repository is made public.*

## Projects

### Vision-Based Robot Arm Teleoperation · *Dec 2026 – Present*
`Python` `MediaPipe` `Computer Vision`

A teleoperation system that turns real-time hand pose from a camera into commands for a physical robotic arm.
- MediaPipe hand landmarks map wrist pose and finger gestures to end-effector motion and gripper control.
- *In progress.*

### [High-Temperature Torsion Testing Machine](https://github.com/sudishp123/Torsion_Machine_Firmware) · *Sep 2024 – Jul 2025*
`C` `STM32` `Python` `Autodesk Inventor`

A hot-rolling simulator built for the UNB Alloy Research Lab.
- Closed-loop stepper motor speed control on an STM32 with quadrature encoder feedback for precise strain-rate regulation.
- Python GUI for real-time data acquisition, with strain-rate and temperature control and live stress–strain output.

### Competition Fuel Transporter Robot · *Sep 2024 – Jan 2025*
`C` `MPLAB X IDE` `Autodesk Fusion` `3D Printing`

A dual-mechanism robot (vacuum intake + claw) controlled over UART with a FlySky RC transmitter.
- Placed 2nd out of 8 teams in a live robotics competition.

## Other repositories
- [RL_HuggingFace](https://github.com/sudishp123/RL_HuggingFace): deep RL coursework from the Hugging Face course
- [Course_IBM_DLRL](https://github.com/sudishp123/Course_IBM_DLRL): IBM Deep Learning and Reinforcement Learning course code
- [CS6735_final_project](https://github.com/sudishp123/CS6735_final_project): CS 6735 final project
- [Smart_Box](https://github.com/sudishp123/Smart_Box): code for the Smart Box project
- [PL-Predictor](https://github.com/sudishp123/PL-Predictor): predicting Premier League matches with machine learning
