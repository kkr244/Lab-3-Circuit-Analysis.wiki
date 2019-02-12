# Lab-3-Circuit-Analysis
# By: Courtney Conklin, Kennedy Krieg, Payton Sullentrop 
# Summary 
For this lab, the first goal is to use Partsim, a simulation software, to verify Kirchhoff's voltage and Kirchhoff's current law. The online software allowed us to create the given circuits that were built on the breadboards in lab on the software and compare the theoretical current and voltage to the measured current and voltage. The second objective for this lab is to apply the superposition and Thevenin's theorems to analyze different electrical circuits while also confirming the validity of these theorems. 
# Materials
- Computer with Partsim software and TinkerCAD circuits software
- Breadboard 
- DC power supply 
- Resistors of the following values: 1kOhms, 2.2kOhms, 5.1kOhms, 4.7kOhms, 220kOhms, 6.8kOhms, 10kOhms, 3.3kOhms, 470kOhms
# Assembly Procedure
Part 1: Series Circuit
1. Follow the schematic that corresponds part one on the lab manual and build the circuit on the breadboard using the correct resistors and 10 volts on the DC power supply. 

![](http://i350.photobucket.com/albums/q405/kkr244/IMG_1607_zpsfoxx57ew.jpg)

2. Build the circuit in the simulation software. 

![](http://i350.photobucket.com/albums/q405/kkr244/lab%203%20part%201%20sim_zpsfx6lqlmb.jpg)

Part 2: Parallel Circuit 
1. Build the specified circuit from the lab manual on the breadboard using the correct voltage and resistors. 

![](http://i350.photobucket.com/albums/q405/kkr244/IMG_1611_zps9ls7isvi.jpg)

2. Repeat by building the circuit in the simulation software. 

![](http://i350.photobucket.com/albums/q405/kkr244/lab%203%20part%202%20sim_zpsm3r4hqe5.jpg)

Part 3: Potentiometer 
1. Do the following calculations to answer the following question: Given a sensor that ranges from 0-19.650K Ohms and a 14.1V input voltage, determine the correct resistance (R?) to place in series with the sensor to yield a voltage output between 0-5V across the sensor.

Part 4: TinkerCAD Circuits
1. Login to TinkerCAD Circuits 
2. Start a simulation and in the components drop down part, switch to starts, then Arduino, and then select blink. 
3. Find and run the starter Analog Input. 
# Test Equipment 
- Fluke, the multimeter, to measure the voltage drop across each resistor in the parallel circuit and series circuit. The multimeter was not used to measure current to prevent more fuses from being blown, but the current was measured on the simulation software. 
# Test Procedure 
Part 1: Series Circuit 
1. Using the voltage probes and setting the units on the multimeter to volts, measure the voltage drop for each resistor in the circuit. 
2. Measure the voltage for each resistor in the circuit on the simulation software. 
3. Do not use the current probes to measure the current in the circuit, only use the simulation to determine the current.
4. Record all the values in a table.

Part 2: Parallel Circuit 
1. Look at the simulation software and determine current I1-I7 from the circuit. 
2. Use the multimeter to measure the voltage drop across resistors R1-R8 and record in a table. 
3. Use the circuit in the simulation software to determine the simulated voltage drop across each resistor. 


# Results
Part 1:

![]( https://i350.photobucket.com/albums/q405/kkr244/lab%203%20part%201_zpskscfgbfe.jpg)

Part 2:

![](http://i350.photobucket.com/albums/q405/kkr244/lab%203%20part%202_zpskkfd6bck.jpg)

The DMMs failed to read the currents therefore the measured values have been left blank. Additionally, for the second portion of part 2, the DC voltage source would only produce 18V.

Part 3: 

<img width="225" alt="screen shot 2019-02-11 at 10 36 40 pm" src="https://user-images.githubusercontent.com/46691831/52610095-a8270600-2e4d-11e9-8d45-2e8d220aacf8.png">

When given a sensor that ranges from 0-19.65 kOhms and a 14.1 voltage, a resistance with 35.76 Ohms needs to be put in series with the sensor to yield a voltage output between 0-5 V across the sensor. Lastly, if the maximum current for the sensor is .4 mA, the sensor will still work. The maximum current for this circuit is 0.39 mA.

# Discussion  
Branches two and three are the only branches that have the same voltage. There is a difference in the voltage in some branches because some resistors are in series and some are in parallel. There is also a difference because of the difference in resistor values. Lastly, overall our simulated values and measured values were similar. 