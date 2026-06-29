# Nonlinear Spring–Mass System Simulation

A MATLAB-based numerical simulation of linear and nonlinear damped spring–mass systems using the Fourth-Order Runge–Kutta (RK4) method. This project compares the dynamic response of different spring-damper models through displacement, velocity, and phase-plane analysis.

---

## Overview

Mechanical systems often exhibit nonlinear behavior due to nonlinear restoring forces and damping effects. Analytical solutions for such systems are generally difficult or impossible to obtain, making numerical methods essential.

This project solves the governing equations of motion for three different spring–mass systems and compares their dynamic behavior over time.

---

## Problem Statement

The nonlinear spring–mass system is governed by

\[
m\frac{d^2x}{dt^2}
+
a\left|\frac{dx}{dt}\right|\frac{dx}{dt}
+
bx^3
=
0
\]

where

- Mass, **m = 2 kg**
- Nonlinear damping coefficient, **a = 5 N/(m/s)²**
- Cubic spring constant, **b = 8 N/m³**

Initial Conditions

- Initial displacement = **0.5 m**
- Initial velocity = **1 m/s**

Simulation interval

- **0 ≤ t ≤ 8 s**

---

## Cases Studied

### Case A — Linear System

\[
m\frac{d^2x}{dt^2}
+
2\frac{dx}{dt}
+
5x
=
0
\]

---

### Case B — Nonlinear Spring

\[
m\frac{d^2x}{dt^2}
+
2\frac{dx}{dt}
+
bx^3
=
0
\]

---

### Case C — Fully Nonlinear System

\[
m\frac{d^2x}{dt^2}
+
a\left|\frac{dx}{dt}\right|\frac{dx}{dt}
+
bx^3
=
0
\]

---

## Numerical Method

The coupled first-order differential equations are solved using the **Fourth-Order Runge–Kutta (RK4)** method.

Simulation parameters

- Time step: **0.01 s**
- Solver: Classical RK4
- Programming Language: **MATLAB**

---

## Results

### Displacement vs Time

![Displacement](images/displacementVStime.png)

---

### Velocity vs Time

![Velocity](images/velocityVStime.png)

---

### Phase Plane (Velocity vs Displacement)

![Phase Plane](images/PhasePlane.png)

---

## Observations

- The **linear system** exhibits damped oscillations with a relatively predictable decay.
- Introducing a **cubic spring** changes the oscillation characteristics due to nonlinear stiffness.
- The **fully nonlinear model** includes both nonlinear stiffness and quadratic air damping, resulting in a different rate of energy dissipation and altered system dynamics.
- The phase-plane trajectories illustrate how each system gradually converges toward equilibrium while following distinct paths.

---

## Project Structure

```
Spring-Mass-System-Simulation/
│
├── spring_mass.m
├── README.md
├── report.pdf
└── images/
    ├── displacementVStime.png
    ├── velocityVStime.png
    └── PhasePlane.png
```

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/Ujjwal-1267/Spring-Mass-System-Simulation.git
```

2. Open MATLAB.

3. Navigate to the project directory.

4. Run

```matlab
spring_mass
```

The program automatically generates

- Displacement vs Time
- Velocity vs Time
- Phase Plane plots

---

## Concepts Used

- Ordinary Differential Equations (ODEs)
- Numerical Integration
- Fourth-Order Runge–Kutta (RK4)
- Nonlinear Dynamics
- Quadratic Damping
- Cubic Spring Model
- Phase Plane Analysis
- MATLAB Programming

---

## Future Improvements

Possible extensions include

- Variable time-step integration
- Energy analysis of the system
- Comparison with Euler and RK2 methods
- Parameter sensitivity analysis
- Interactive simulation using MATLAB App Designer

---

## Author

**Ujjwal Arora**

Chemical Engineering, IIT Ropar