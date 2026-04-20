
# 3-DOF Cylindrical Robotic Manipulator for Fastener Sorting

## 📌 Overview
This project presents the design and development of a **3-DOF cylindrical robotic manipulator** integrated with a **computer vision-based fastener sorting system**. The system is capable of identifying and sorting fasteners (such as nuts and bolts) using real-time image processing and controlled robotic motion.

The project demonstrates the integration of **robotics, embedded systems, and computer vision** to achieve an automated pick-and-place operation.

---

## ⚙️ System Architecture

The system consists of three main components:

1. **Robotic Manipulator (3-DOF)**
   - Cylindrical configuration (Rotational + Linear + Vertical motion)
   - Designed for pick-and-place tasks

2. **Computer Vision Module**
   - Implemented using OpenCV on Raspberry Pi
   - Detects and classifies fasteners based on visual features

3. **Control System**
   - Coordinates perception and actuation
   - Executes movement based on sorting decisions

---

## 🔧 Hardware Components
- Raspberry Pi
- Motors / Actuators (for joints)
- Motor drivers
- Camera module
- Mechanical structure (custom-built manipulator)

---

## 💻 Software Stack
- Python / C++
- OpenCV (for image processing)
- Embedded control (Raspberry Pi / Arduino if used)

---

## 🧠 Key Features
- Real-time object detection and classification
- Automated sorting using robotic manipulation
- Implementation of forward and inverse kinematics
- Integration of vision and control systems
- Optimized for embedded execution

---

## 🔍 Working Principle

1. The camera captures images of fasteners.
2. Image processing algorithms detect and classify objects.
3. The system determines the target position.
4. Inverse kinematics is used to compute joint parameters.
5. The manipulator moves and performs pick-and-place sorting.

---

## 📐 Kinematics

The manipulator uses:
- **3 Degrees of Freedom (DOF)**
- Forward kinematics for position calculation
- Inverse kinematics for motion planning

---

## 🚀 Results
- Successfully demonstrated sorting of fasteners based on visual characteristics
- Achieved reliable operation in real-time conditions
- Validated motion accuracy and repeatability of the manipulator

---

## 📷 Demo
<img width="691" height="1125" alt="image" src="https://github.com/user-attachments/assets/44fc0ab4-b3e4-4b18-8389-64b775bc83d8" />


---
