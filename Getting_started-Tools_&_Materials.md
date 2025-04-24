# Tools


## Multimeter

Multimeters measure electrical properties like voltage, current, and resistance, and can be used to debug circuits.

### Reading multimeters
![multimeter_overview](https://github.com/user-attachments/assets/0a2123d5-3d14-4aa3-a550-b0b50a77961f)

* The display will show various numeric values of the different measurements we take with the multimeter.
* By changing the position of the measurement selector switch, we will be able to configure the multimeter to measure different parameters.
* Depending on the parameters we want to measure, the connection of the terminals should be done in an appropriate manner.

### Choosing a multimeter
* Voltage reading
* Current reading
* Resistance reading, from at least 10 Ohm to 1M Ohm
* Continuity detection (with acoustic feedback)

### How to use a multimeter

#### Reading voltage

* Place the measurement selector in the Volts (V) section
* Black terminal in the COM (common port)
* Red terminal in the V|Ω|mA terminal

The selected scale (highest limit it can measure) will depend on the voltage you are trying to measure, i.e. for a 9V voltage choose a scale of 20

![voltage](https://github.com/user-attachments/assets/c5ed9b18-03e1-42b4-9351-148af8c14c66)

* The black terminal (Common) should be placed in the point of the circuit closer to the ground "-" terminal of the battery.

* The red terminal should be placed in the point you want to know what is the voltage in the circuit.

![voltage_reading](https://github.com/user-attachments/assets/2a9ab08a-2820-4916-ba26-50a434b23f57)

This image shows how to read the voltage in an LED.

* The black terminal checks the negative terminal of the LED (connected to the negative/black pole of the battery)

* The red terminal checks the position terminal of the LED

#### Reading resistance

In order to measure resistance, the measurement selector should be in the Ohm section. 

![resistance](https://github.com/user-attachments/assets/a1226671-159d-4dc0-8bd1-34ffaf29e1ca)

The scale to measure resistance is the same as for voltage - choose a range you expect the value to fall between.

Resistance should be measured in the resistor only, not when it is attached to other components.

#### Reading current

Reading current is a little bit more complex than reading voltage or resistance. In order to make current with the multimeter, first you will need to connect the red terminal to the 10A(DCA) connector and place the selector in the A section.

![current](https://github.com/user-attachments/assets/76002081-a277-462f-b1a5-3c315d440641)

The image below shows how to read the current flowing through a circuit with a LED and a resistor. Here, you can see how the multimeter is connected in series with the resistor and the LED, as if it was one more component of the circuit.

![current_reading](https://github.com/user-attachments/assets/40514573-58cb-4165-ab58-1015bcd2075c)

#### Continuity Testing

This tells you whether a material is conductive or not.

"Touch" the material with both terminals
* OL / 0 = not conductive
* 1 + Beep = conductive

# Resources
[Arduino: Multimeters](https://docs.arduino.cc/learn/electronics/multimeter-basics/)