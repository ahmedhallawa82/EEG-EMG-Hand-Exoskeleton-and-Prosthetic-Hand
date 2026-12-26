# Simulink

One MATLAB script per case builds the Simulink model of the closed control loop: `build_case1_simulink.m` (three actuators of the exoskeleton) and `build_case2_simulink.m` (five actuators of the prosthetic hand). The diagrams below are drawn from the blocks and connections written in each script.

## Case 1: hand exoskeleton

![Block diagram of the Case 1 model](Case1_Hand_Exoskeleton/case1_model_diagram.png)

## Case 2: prosthetic hand

![Block diagram of the Case 2 model](Case2_Prosthetic_Hand/case2_model_diagram.png)

## How the loop works

1. **Command.** Two steps give close (1 s) and open (6 s), the output of the EEG classifier or of the EMG threshold.
2. **Reference.** The command is scaled to the closing travel and its speed is limited.
3. **PID controller.** It compares the reference with the measured position. Its output is limited to the supply of 12 V.
4. **Actuator.** The voltage sets the speed, the load force lowers it, and a first-order lag and two integrations give speed and position.
5. **Load.** From the position come the contact with the object and the force. Case 1 includes the Bowden cable and the joint torques, Case 2 the friction and the force limit.
6. **Scopes.** Position, force and voltage.

The parameters and equations are those of [`04_MATLAB`](../04_MATLAB), where they are run and checked in GNU Octave.

## Run

Open MATLAB in the folder of the case and run the script. It builds the `.slx` file, simulates 10 s and opens the scopes.
