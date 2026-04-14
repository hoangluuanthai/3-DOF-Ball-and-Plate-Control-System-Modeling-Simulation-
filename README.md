# 3-DOF Ball and Plate Control System (Modeling & Simulation)

## 📝 Overview
This project focuses on the theoretical research, mathematical modeling, and simulation of a 3-Degree of Freedom (3-DOF) Ball and Plate stabilization system. The primary goal is to maintain a ball at a specific coordinate on a tilting platform or follow a predefined trajectory by calculating precise motor angles through advanced control algorithms.

## 🚀 Technical Highlights

### 1. Kinematics Modeling
* **Forward Kinematics:** Determined the plate's orientation $(\alpha, \beta)$ based on the 3-servo motor angles.
* **Inverse Kinematics:** Derived the required servo positions to achieve a specific plate tilt, ensuring the ball's movement is precisely controlled.

### 2. Dynamics (Euler-Lagrange Method)
* Established the system's equations of motion using the **Euler-Lagrange** formulation:
    $$L = T - V$$
    where $L$ is the Lagrangian, $T$ is kinetic energy, and $V$ is potential energy.
* Derived nonlinear differential equations to describe the ball's acceleration relative to the plate's inclination, accounting for gravitational and inertial forces.

### 3. Control Strategy
* Designed a **PID (Proportional-Integral-Derivative)** control loop in Simulink to stabilize the ball's position.
* Performed PID tuning to optimize the system's response, focusing on:
    * **Minimizing Overshoot:** Ensuring the ball doesn't roll off the plate.
    * **Settling Time:** Achieving rapid stabilization at the target coordinates.
* Analyzed system stability and disturbance rejection through various simulation scenarios.

### 4. Simulation & Verification
* Developed a complete simulation environment in **MATLAB & Simulink**.
* Verified the mathematical model against theoretical expectations using step response and trajectory tracking analysis.

## 🛠 Technology Stack
* **Software:** MATLAB & Simulink.
* **Toolboxes:** Symbolic Math Toolbox, Control System Toolbox.
* **Methodologies:** Euler-Lagrange Dynamics, PID Control, Numerical Integration.

## 📊 Simulation Results
*(Note: Upload your result images to the assets folder and update the links below)*

* **System Architecture:**
![Simulink Diagram](assets/simulink_model.png)
* **Position Response Plot:**
![Step Response](assets/scope_result.png)

## 📁 Project Structure
* `matlab_scripts/`: Contains `.m` files for parameter initialization and kinematic calculations.
* `simulink_models/`: Contains `.slx` files for the closed-loop control simulation.
* `mathematics/`: Derivations of the system's dynamics (PDF or LaTeX files).
* `assets/`: Visual results, including response plots, block diagrams, and demo clips.

---
**Author:** Hoang Luu An Thai  
**Major:** Electrical & Electronics Engineering  
**University:** Ho Chi Minh City University of Technology (HCMUT)
