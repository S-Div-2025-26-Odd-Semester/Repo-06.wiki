# 7.1 MOTOR SIZING CALCULATIONS
## X-AXIS MOTOR CALCULATIONS:
### X-Axis Motor Calculations

· Mass Breakdown:

· Base plate: 68.544 g

· Side plates (0.74 × 2): 1.48 g

. Threaded rod (8.73 x 24.72): 215.8 g

· Plain rod (8.03 x 23.55): 189.1 g

· Motor base plate: 6.21 g

· Spring holder: 19.04 g

· Pen holder: 39.04 g

· Total Mass (m): 539.21 g = 0.539 kg

. Total Weight Force (Fw): 0.539 kg x 9.81 m/s2 =5.29 N

. Friction Force (Ff): u x Fw = 0.13x 5.29 N =0.687N

. Required Torque: 0.275 N-mm

. Total Torque (including F.O.S = 1.5): 0.275 x 1.5 = 0.412 N-mm

. Motor Selection: NEMA-17 Stepper Motor. It produces a torque of 4.8 kg-cm (~
470 N-mm), which is more than sufficient for this application.

## Y-AXIS MOTOR CALCULATIONS:
### Y-Axis Motor Calculations

. Mass Breakdown: Identical components to X-Axis (excluding pen/spring holder).

· Total Mass (m): 532.51 g = 0.532 kg
. Total Weight Force (Fw): 0.532 kg x 9.81 m/s2 = 5.22 N
. Friction Force (Ff): 0.13 x 5.22 N = 0.679 N
. Required Torque: 0.250 N-mm

. Total Torque (including F.O.S = 1.5): 0.250 × 1.5 = 0.375 N-mm

. Motor Selection: NEMA-17 Stepper Motor. The torque requirement is well within the
motor's capacity.

## Z-AXIS MOTOR CALCULATIONS:
### Z-Axis Motor Calculations

. Total Mass to be Lifted: 58.08 g = 0.058 kg
. Total Force (F): 0.058 kg x 9.81 m/s2 = 0.569 N
. Required Torque: 0.04 N-m (40 N-mm)

. Motor Selection: 9g Servo Motor.

. Note: A standard 9g servo (e.g., SG90) produces roughly 1.6 kg-cm (~ 157 N-mm
), easily handling the 40 N-mm requirement.
# 7.2 ADAPTER CALCULATIONS:
## ADAPTER SELECTION:
POWER VALUE=2 * 5 * 1.2=12V
BASED ON THE POWER VALUE CALCULATIONS A 12V-2A ADAPTER IS SUITABLE TO RUN THE MOTORS.