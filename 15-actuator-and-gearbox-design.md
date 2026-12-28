# Stage 15: Actuator and Gearbox Design

File 02 taught you to drive a motor and file 03 taught you to design parts. This stage joins them: choosing a motor and a gearbox, and building a joint that is strong, backdrivable and controllable. Items marked "search-confirmed" were found on 25 Nov 2026, and the rest come from memory.

## The core idea: quasi-direct drive

A quasi-direct-drive (QDD) actuator pairs a large, torque-dense brushless motor with a low reduction, typically somewhere between 3:1 and 10:1. The goal is an actuator that is robust, highly backdrivable and able to sense force through its own motor current, which makes impedance control possible (search-confirmed from the OpenTorque and cycloidal QDD pages). This is the philosophy behind the MIT Mini Cheetah actuator and most modern legged robots.

## Gearbox types and their trade-offs

Planetary gearboxes are compact and common. Cycloidal drives give high torque density, low backlash and resistance to shock loads, which is why a recent legged-robot paper favours them over planetary designs for dynamic tasks (search-confirmed). Harmonic drives give very high ratios and almost no backlash but are less backdrivable, and a thesis comparison chart in the search places them far above 30:1, while capstan and spur arrangements suit lower ratios. Learn the trade between ratio, backlash, efficiency, backdrivability and cost before choosing.

## Open-source actuators you can build

### Courses and reading lists

- [MIT 6.832 Underactuated Robotics](https://underactuated.csail.mit.edu/) - dynamics, transmission effects, motor limits and force control.
- [Modern Robotics: Mechanics, Planning, and Control](https://modernrobotics.org/) - actuator torque, kinematics and dynamics from first principles.
- [SimpleFOC documentation](https://docs.simplefoc.com/) - open course-like guides for FOC motor control and tuning.

### Open 3D-printable actuators

- [G-Levine/OpenTorque-Actuator](https://github.com/G-Levine/OpenTorque-Actuator) - MIT-style quasi-direct-drive actuator with 3D-printed structure and documented build.
- [bbokser/sprydrive](https://github.com/bbokser/sprydrive) - low-cost 3D-printed QDD actuator with motor, gearbox and housing files.
- [AaedMusa/OpenQDD](https://github.com/AaedMusa/OpenQDD) - compact cycloidal or planetary 3D-printed QDD prototypes.
- [open-dynamic-robot-initiative/open_robot_actuator_hardware](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware) - open actuator mechanisms and hardware used by research robots.

### Open-source tendon-driven hands

Tendon hands route actuated cable reels to one or more joints per finger. The hand is usually 3D-printable, while the motors and motor controllers may remain external.

- [TheRobotStudio/HOPEJr](https://github.com/TheRobotStudio/HOPEJr) - open DIY humanoid with a 3D-printable dexterous hand and tendon or cable-driven finger mechanisms.
- [pollen-robotics/AmazingHand](https://github.com/pollen-robotics/AmazingHand) - open 8-degree-of-freedom 3D-printable robotic hand, with CAD and motor control.
- [leap-hand/LEAP_Hand_API](https://github.com/leap-hand/LEAP_Hand_API) - low-cost, 3D-printable four-finger LEAP Hand API; it is useful as a compact alternative to tendon routing.
- [real-stanford/universal_manipulation_interface](https://github.com/real-stanford/universal_manipulation_interface) - open 3D-printed handheld gripper and tendon-friendly collection hardware, not a complete dexterous hand.

### [G-Levine/OpenTorque-Actuator](https://github.com/G-Levine/OpenTorque-Actuator)
An open implementation of the MIT-style QDD scheme with 3D-printable parts. The project page says the latest version weighs 1150 g and gives 80 N·m peak torque (search-confirmed).

### [bbokser/sprydrive](https://github.com/bbokser/sprydrive)
An affordable QDD actuator made from a brushless outrunner motor, a low-cost metal gearbox and a 3D-printed housing, with a build guide (search-confirmed). A Hackaday log reports about 0.13 degrees of output backlash.

### OpenQDD and OpenCycloid
OpenCycloid is a 3D-printed cycloidal actuator, and its author says it grew out of building Aaed Musa's OpenQDD design and using his parametric two-disk cycloidal generator for Fusion 360 (search-confirmed on Instructables).

### Open-source 3D-printed QDD research designs
A 2022 paper presents two open QDD actuators built from off-the-shelf and 3D-printed parts for under 200 USD each, sized for 8 to 15 kg robots (search-confirmed). A Hackster article describes a 3D-printable QDD actuator that costs as little as 40 USD and reaches nearly 30 N·m of holding torque, using a planetary gearbox generated with the open-source pygeartrain tool (search-confirmed).

### KRC-Actuator
A maker built twelve actuators for a robot dog, each with a 9:1 3D-printed cycloidal gearbox and a custom FOC driver board, and released CAD, PCB, firmware and host tools under the MIT licence (search-confirmed). It is a complete reference of mechanics, electronics and firmware together.

### Berkeley Humanoid Lite
An open-source, 3D-printed humanoid whose core is a modular 3D-printed gearbox (search-confirmed). See also file 09 for humanoid projects.

## Tools for designing your own

Use the CAD-as-code tools from file 03 to parameterise gear designs, [pygeartrain](https://github.com/EelcoHoogendoorn/pygeartrain) for planetary layouts (owner confirmed by a repository check on 25 Nov 2026), and motor-sizing calculators from your motor vendor. Pair the mechanical work with the dynamometer approach in file 11 to measure what you built.

## Selection and thermal limits

Choose a motor by its torque constant, winding resistance and thermal limits, then size the gear ratio so the peak load sits near the motor's efficient region. Continuous torque is limited by heat, not by the peak figure, so measure winding temperature during tests. Quantisation, cogging and friction set your torque resolution at low speed.

## Practice projects

Size a QDD joint for a 0.3 m link carrying 1 kg at its end, listing motor, ratio, peak and continuous torque. Print and assemble SpryDrive or OpenCycloid, then measure backlash with a dial indicator. Run the joint on your FOC driver, estimate torque from current, and compare it with a load cell reading from your test bench.
