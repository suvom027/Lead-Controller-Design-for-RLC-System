# Lead Controller Design for an RLC System

## Project Overview

This project focuses on improving the performance of an underdamped RLC control system by designing a Lead Controller.

The original (uncompensated) system exhibited high overshoot, longer settling time, and slower transient response. To overcome these limitations, a Lead Controller was designed using the Root Locus method and implemented in MATLAB, Proteus, and hardware.

The results demonstrate significant improvements in system stability and response speed.

---

## Problem Statement

The uncompensated RLC system showed:

- High overshoot
- Longer settling time
- Slower peak response
- Underdamped behavior

The objective was to design a controller that would:

- Reduce overshoot
- Reduce settling time
- Reduce peak time
- Improve system stability

---

## System Parameters

| Parameter | Value |
|-----------|--------|
| Resistance (R) | 60 Ω |
| Inductance (L) | 10 mH |
| Capacitance (C) | 1 μF |
| Damping Ratio (ζ) | 0.3 |

---

## Plant Transfer Function

The transfer function of the RLC plant is:

\[
G(s)=\frac{10^8}{s^2+6000s+10^8}
\]

---

## Design Procedure

### Step 1: Design the Uncompensated System

The RLC circuit was first modeled using the given values of R, L, and C.

The transfer function was derived and analyzed using:

- Root Locus
- Step Response
- Closed-Loop Pole Analysis

This established the baseline performance of the system.

---

### Step 2: Analyze Performance

The uncompensated system exhibited:

- Overshoot ≈ 61%
- Slow transient response
- Larger settling time

These results indicated that compensation was required.

---

### Step 3: Determine Desired Specifications

The target was to:

- Reduce Peak Time (Tp) by approximately half
- Reduce Settling Time (Ts)
- Improve damping characteristics

---

### Step 4: Design the Lead Controller

A Lead Controller was selected because it:

- Increases system stability
- Improves transient response
- Shifts dominant poles toward the left-half plane

General Lead Controller form:

\[
G_c(s)=K\frac{s+z}{s+p}
\]

where:

- K = Controller Gain
- z = Controller Zero
- p = Controller Pole
- p > z

---

### Step 5: Pole-Zero Placement

Using Root Locus analysis:

1. Desired dominant pole locations were selected.
2. Required phase lead was calculated.
3. Controller zero and pole were placed.
4. Controller gain was adjusted.

The new Root Locus confirmed that the compensated poles moved toward the desired locations.

---

### Step 6: MATLAB Verification

The designed controller was verified using MATLAB.

Analysis performed:

- Root Locus
- Step Response
- Closed-Loop Pole Analysis

The results showed a significant improvement in transient response.

---

### Step 7: Proteus Implementation

The controller circuit was implemented in Proteus.

Controller gain was realized using resistor networks and tested with the RLC plant model.

The Proteus output closely matched MATLAB simulation results.

---

### Step 8: Hardware Implementation

The Lead Controller circuit was built using physical components and tested experimentally.

Hardware results were compared with:

- MATLAB Simulation
- Proteus Simulation

All results showed good agreement.

---

## Results

| Parameter | Uncompensated | Compensated |
|------------|--------------|-------------|
| Overshoot | 61% | 40.3% |
| Peak Time | 0.000677 s | 0.000151 s |
| Settling Time | Higher | Reduced |

---

## Key Achievements

✔ Improved system stability

✔ Reduced overshoot

✔ Reduced peak time

✔ Reduced settling time

✔ Successful hardware validation

✔ Close agreement between simulation and experimental results

---

## Software Used

- MATLAB
- Control System Toolbox
- Proteus Design Suite

---

## Hardware Components

- Resistors
- Capacitors
- Inductors
- Operational Amplifier
- Power Supply
- Oscilloscope

---

## Future Improvements

Future work may include implementing a Lag-Lead Compensator to improve both transient and steady-state performance.

---

## Team Members

- Azad Hossain Saykat (021221017)
- Sazzad Hossen (021221026)
- Suvom Karmakar (021221027)
- Tahman Hossain (021221099)


## License

This project is developed for academic and educational purposes.
