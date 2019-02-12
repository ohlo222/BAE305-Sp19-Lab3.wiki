# BAE305-Lab3
# By: Spencer Givan, Chrissy Witt and Olivia Lohre
# Summary
The first part of this lab is how Circuit simulation is formed online. This is a helpful tool for when there is trouble measuring accurate values, or before you build the physical circuit you can have an estimation of what values your circuit should be reading. Computer software circuit simulators can also calculate ideal theoretical behavior from Kirchhoff’s Laws and allows you to try out many variations of the designed circuit. So, in this lab we will be using using the simulation software provided to verify Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits.

Our Overall Tasks are
- To verify the validity of KVL and KCL laws.
- To apply the superposition and Thevenin’s theorems to the analysis of electrical circuits.
- To confirm the validity of Thevenin’s and superposition theorems.

# Materials
- Breadboard 
- Resistors with the following values, (in Ohms, K = 10^3)
  - 220, 1K, 2.2K, 3.3K, 4.7K, 6.8K, 10K, 470K
- Laptop to access Partsim.com and TinkerCAD.
  
# Assembly Procedures
Build the circuit below for Part 1.

![bae305- lab3-picture9](https://user-images.githubusercontent.com/46691734/52610433-19b38400-2e4f-11e9-87c9-c5d340b179ff.JPG)

Build the circuit below for Part 2.

![bae305- lab3-picture10](https://user-images.githubusercontent.com/46691734/52610489-4ebfd680-2e4f-11e9-87fe-bd13a0a8f3b0.jpg)

# Test Equipment
- DC Power Supply
- Generic Digital Multimeter (DMM)

# Test Procedures
Part 1- Series Circuit
- Using voltage probes from the provided DMM, measure the voltage drop across each resistor in the above circuit (both simulation and on the breadboard).
- Using the current probe measure the current in the circuit (simulation only – We have lost too many multimeter fuses!).
- Record the results.

Part 2- Parallel Circuit
Part 2.1- KCL
- Measure and record the branch currents I1, I2, I4, I5, I6, I7. (Branch numbers refer to resistors.) Make sure to identify the direction of the current as this will have an impact on the circuit.
- Verify that the current leaving is equal to the current entering any node.

Part 2.2- KVL
- Using voltage probes from the provided DMM, measure and record the voltage drop across all resistors. R1-R8. From the second circuit.

Part 3- Potentiometer
- Given a sensor that ranges from 0-19.650K Ohms and a 14.1V input voltage, determine the correct resistance (R?) to place in series with the sensor to yield a voltage output between 0-5V across the sensor. Below is the provided visual aid for the problem.

![bae305- lab3-picture11](https://user-images.githubusercontent.com/46691734/52610567-b9711200-2e4f-11e9-8b59-94b715ce9674.JPG)

Part 4- TinkerCAD Circuits
- Login to TinkerCAD Circuits. (An online website)
- Start a simulation and in the components drop down switch to "Starters->Arduino" and select "Blink".
- Find and run the starter Analog Input. This should change the rate of blinking of the light on the arduino.

# Test Results

Featured in the first table is a list of the various resistors worked with in this lab. The idea behind this task was to identify the expected resistances from the color code and see if the actual resistance measured by the DMM is accurate.

<img width="297" alt="bae305- lab3-picture1" src="https://user-images.githubusercontent.com/46691734/52607950-41521e80-2e46-11e9-866b-bce71ac5e9fe.png">

**Part 1: Series Circuit**

![bae305- lab3-picture3](https://user-images.githubusercontent.com/46691734/52608918-6f852d80-2e49-11e9-8f47-aaa6512d526f.gif)

This second table features the results from the above circuit when measuring the current on both the DMM and through the Partsim simulation.

<img width="297" alt="bae305- lab3-picture2" src="https://user-images.githubusercontent.com/46691734/52608809-08677900-2e49-11e9-833d-35cc77daaed5.png">

**Part 2: Parallel Circuit**

<img width="527" alt="bae305- lab3-picture4" src="https://user-images.githubusercontent.com/46691734/52609219-7f514180-2e4a-11e9-9b2a-53f1438d8cd1.png">

The second and third tables feature the results from the above circuit when measuring the current on both the DMM and through the Partsim simulation. The DMM being used had difficulties so the 'Measured Current' for each point was unable to be found.

<img width="297" alt="bae 305 simulations 5" src="https://user-images.githubusercontent.com/46691734/52609230-8aa46d00-2e4a-11e9-8fa5-3426ec6d1cd9.png">

<img width="297" alt="bae305- lab3-picture6" src="https://user-images.githubusercontent.com/46691734/52609905-f2f44e00-2e4c-11e9-8836-b3a9ae0812ca.png">

**Part 3: Potentiometer**

For the last table, the second circuit option was chosen to be assessed. R1, R2 and R3 were all found with different given Vout values. The Vout values were given respectively: 3.63 V, .354 V and 1.09 V. We used the circuit on the far right because of how the one on the left wouldn't give us a value with the way we were solving the equation.

<img width="208" alt="bae305- lab3-picture7" src="https://user-images.githubusercontent.com/46691734/52610117-c0972080-2e4d-11e9-8d16-dfb34ba7297a.png">

**Part 4: TinkerCAD Circuits**

<img width="261" alt="bae305- lab3-picture8" src="https://user-images.githubusercontent.com/46691734/52610227-55018300-2e4e-11e9-8c7a-dc1776bc74a1.PNG">

# Discussion
From an overall standpoint, the values that were simulated on PartSim were very close to the actual measured values. This showed that the errors could be caused by human error and that the circuits were properly built.

- Q1: In your lab report show currents entering and leaving a node using equations. (Ex: I5 = I6 + I7). 

- Node 1 
  - I1 = I2 + I4 + I5

  -Simulated: 2.633mA = 0.944mA + 0.662mA + 1.026mA
  -Actual: 3.173mA = 0.742mA + 1.939mA + 1.748mA

- Node 2
  - I5 = I6 + I7
  
  -Simulated: 1.026mA = 1.015mA + 0.009299mA
  -Actual: 1.939mA = 1.748mA + 0.191mA

- Q2: Which branches have the same voltage? Which do not?

When looking at the voltage across branches R2 and R3 is the same voltage as R4. As well as, R6 is equal to R7 and R8. Meaning, they share the same nodes and are in parallel with each other. So, wehn they are placed in series, it creates a voltage difference across the resistor. Because R5 is in series with the two branches in parallel, this creates the two different voltages. 


- Q4: What is the sensor resistance (R1) when the sensor reads 3.63V?

56.68 kOhms

- Q5: What is the sensor resistance (R2) when the sensor reads .354V?

763.02kOhms

- Q6: What is the sensor resistance (R3) when the sensor reads 1.09V?

234.54 kOhms

- Q7: If the maximum current for the sensor is .4mA, will the sensor work with this circuit? What is the maximum current for this circuit?

3.94x10^-4 A