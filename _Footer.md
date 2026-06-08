Motor Selection

Selected Motor
* Motor Type: DC Geared Motor
* Number of Motors: 4
* Rated Voltage: 12 V DC
* Wheel Diameter: 5 cm
* Robot Weight: 3 kg

 Motor Sizing Calculation

Weight Force
The total weight force acting on the robot is:

W = mg
Where:
* m = 3 kg
* g = 9.81 m/s²

Therefore:
W = 3 × 9.81 = 29.43 N

 Required Torque

The torque required to drive the wheel is calculated as:
T = F × r

Where:
* F = 0.88 N (estimated driving force)
* r = 0.025 m (wheel radius)

Therefore:
T = 0.88 × 0.025 = 0.022 N·m

 Torque per Motor

Since four motors are used:
T_motor = T / 4
T_motor = 0.022 / 4 = 0.0055 N·m

Safety Factor
Applying a safety factor of 3:
T_recommended = 0.0055 × 3
T_recommended ≈ 0.017 N·m

 Conclusion

A 12 V DC geared motor was selected for the cleaning robot. Based on the robot mass of 3 kg and a wheel diameter of 5 cm, the required torque per motor is approximately 0.017 N·m after applying a safety factor of 3. Four DC geared motors are used to provide adequate traction, stability, and load-carrying capability during cleaning operations.

Motor Used: 12 V Low RPM DC Geared Motor (4 Motors)
A low RPM DC geared motor was selected to provide high torque at low speed. Since the robot weighs approximately 3 kg and uses 5 cm diameter wheels, high torque is more important than high speed. Four low RPM DC geared motors are used to ensure smooth movement, better traction, and sufficient pulling force for cleaning operations.