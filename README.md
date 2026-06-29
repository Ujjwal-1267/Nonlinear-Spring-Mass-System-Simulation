# Nonlinear Spring–Mass System Simulation

A MATLAB-based numerical simulation of linear and nonlinear damped spring–mass systems using the Fourth-Order Runge–Kutta (RK4) method. The project compares the dynamic response of different spring–mass models through displacement, velocity, and phase-plane analysis.

---

## Overview

Spring–mass systems are widely used to study the dynamic behavior of mechanical systems. While linear models are suitable for small displacements, many real-world systems exhibit nonlinear stiffness and damping characteristics.

This project numerically solves and compares three different spring–mass models using the classical Fourth-Order Runge–Kutta (RK4) method.

---

## Problem Statement

The nonlinear spring–mass system is governed by

```
m(d²x/dt²) + a|dx/dt|(dx/dt) + bx³ = 0
```

where

| Parameter | Value |
|-----------|------:|
| Mass (m) | 2 kg |
| Nonlinear damping coefficient (a) | 5 N/(m/s)² |
| Cubic spring constant (b) | 8 N/m³ |

### Initial Conditions

| Quantity | Value |
|----------|------:|
| Initial displacement | 0.5 m |
| Initial velocity | 1 m/s |

Simulation time:

```
0 ≤ t ≤ 8 s
```

---

## Cases Studied

### Case A – Linear System

```
m(d²x/dt²) + 2(dx/dt) + 5x = 0
```

---

### Case B – Nonlinear Spring

```
m(d²x/dt²) + 2(dx/dt) + bx³ = 0
```

---

### Case C – Fully Nonlinear System

```
m(d²x/dt²) + a|dx/dt|(dx/dt) + bx³ = 0
```

---

## Numerical Method

The governing second-order differential equation is converted into two coupled first-order differential equations and solved using the **Fourth-Order Runge–Kutta (RK4)** method.

**Simulation Parameters**

- Numerical Method: Fourth-Order Runge–Kutta (RK4)
- Programming Language: MATLAB
- Time Step: 0.01 s
- Simulation Duration: 8 s

---

## Results

### Displacement vs Time

![Displacement vs Time](images/displacementVStime.png)

---

### Velocity vs Time

![Velocity vs Time](images/velocityVStime.png)

---

### Phase Plane (Velocity vs Displacement)

![Phase Plane](images/PhasePlane.png)

---

## Observations

- The **linear system** exhibits damped oscillations with a predictable decay.
- The **nonlinear spring model** modifies the oscillation pattern because the restoring force depends on the cube of displacement.
- The **fully nonlinear model** introduces quadratic air damping, resulting in faster energy dissipation at higher velocities.
- The phase-plane plots illustrate how all systems gradually converge toward equilibrium while following different trajectories.

---

## Project Structure

```
Nonlinear-Spring-Mass-System-Simulation/
│
├── README.md
├── spring_mass.m
├── Nonlinear_Spring_Mass_System_Report.pdf
└── images/
    ├── displacementVStime.png
    ├── velocityVStime.png
    └── PhasePlane.png
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/Ujjwal-1267/Nonlinear-Spring-Mass-System-Simulation.git
```

2. Open MATLAB.

3. Navigate to the project directory.

4. Run

```matlab
spring_mass
```

The script automatically generates:

- Displacement vs Time
- Velocity vs Time
- Phase Plane

---

## Concepts Used

- MATLAB Programming
- Numerical Methods
- Fourth-Order Runge–Kutta (RK4)
- Ordinary Differential Equations (ODEs)
- Nonlinear Dynamics
- Mechanical Vibrations
- Cubic Spring Model
- Quadratic Air Damping
- Phase Plane Analysis

---

## Future Improvements

Potential extensions include:

- Variable time-step integration
- Energy analysis of the system
- Comparison with Euler and RK2 methods
- Parameter sensitivity analysis
- Interactive MATLAB App Designer interface

---

## Author

**Ujjwal Arora**

Department of Chemical Engineering

Indian Institute of Technology Ropar