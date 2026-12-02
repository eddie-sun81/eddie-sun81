# Eddie Sun

Purdue Aerospace Engineering (AAE) undergraduate focused on spacecraft/propulsion hardware, GNC, thermal, FEA, and autonomy.
Portfolio: [eddiesun.netlify.app](https://eddiesun.netlify.app)

## Aerospace simulation projects

| Repository | Domain | Key Methods / Standards | Verified Result |
|---|---|---|---|
| [spacecraft-2u-thermal-sim](https://github.com/eddie-sun81/spacecraft-2u-thermal-sim) | Spacecraft thermal | 8-node transient model, LEO orbit loads, trade studies, Monte Carlo (200 runs) | Flight config peak junction 50.3 °C vs 65 °C limit (14.7 °C margin); 0 of 200 runs exceed limits |
| [tvc-gimbal-gnc-sim](https://github.com/eddie-sun81/tvc-gimbal-gnc-sim) | Propulsion GNC | 6-DOF quaternion dynamics, 400 Hz EKF, LQR vs PID, tolerance stack-up, Monte Carlo | LQR 44.6° phase margin with 15 ms delay; 98% pass rate over 100 runs |
| [rocket-injector-cfd](https://github.com/eddie-sun81/rocket-injector-cfd) | Propulsion / CFD | Doublet and pintle hydraulic sizing, cavitation limits, 2D orifice flow solver, OpenFOAM/Fluent export | 0.25 kg/s design flow at 60 psi; DMLS roughness costs 4.1% Cd vs reamed |
| [clevis-bracket-fea](https://github.com/eddie-sun81/clevis-bracket-fea) | Structures / FEA | MMPDS 6061-T6 allowables, margin-of-safety hand calcs, SIMP topology optimization, nonlinear J2 FEA | Rev B mass −37.2% (161.5 g → 101.5 g); minimum margin +0.54; first yield at 1.92× limit load |
| [gps-denied-uav-autonomy](https://github.com/eddie-sun81/gps-denied-uav-autonomy) | Autonomy / navigation | Visual-inertial EKF, optical flow, A*/spline planning, Monte Carlo (100 runs) | 0.11 m RMS horizontal error vs 14.8 m IMU-only; 0 collisions, 0.15 m landing CEP95 |

## Technical stack

Python/SciPy, MATLAB, C++/Embedded, Fusion 360, KiCad.
ANSYS, OpenFOAM, and ROS 2 workflows.
