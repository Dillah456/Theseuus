# Lesson 1 : Identify use case of a PSU
The constant supply of electricity is measured in volts, and specific devices require specific voltages
The voltage of the AC power supply available in homes and offices is typically 100–250 V, depending on geography and electricity standards. This high voltage power needs to be converted to the low voltage level required to operate DC-dependent devices, which is 5–12 V. To do this, step down transformers and an arrangement of other electrical components are typically used.Input voltages vary by geography and local electrical standards. The regulator must be set to the right input voltage for the PSU to function correctly.

The PSU converts high voltage alternating current (AC) drawn from the power mains into low voltage direct current (DC). DC is required to operatecomputer circuits and certain mechanical elements.It is important to maintain a constant supply of electricity. This is needed to generate, transmit, and maintain the electrical signal pulses required to operate the electronic and mechanical elements of a computer.A PSU, is sometimes called a switched-mode power supply (SMPS).

PSUs were used well before personal computers (PCs) became popular. Devices such as radio receivers, televisions, and gaming consoles use different PSU types to manage power requirements

## Evolution
### First Gen
The first dedicated, built-in PSU used inside a PC was designed for the Apple II by Atari engineer, Rod Holt. Before this time, cases, PSUs, radio frequency (RF) converters, and RF-converter PSUs were sold separately. These elements were used to connect the computer board to a home television set. The keyboard was sold separately too.

### Second Gen
Early computers operated using combinations of DC +/-3.3 V, +/-5 V, and +/-12 V power. Different voltages were used to power different elements of the computer or the attached peripheral devices. In modern computers, +12 V supply is used for cooling fans, hard disk drives (HDDs), serial interfaces, and high-powered graphics processing units (GPUs). +3.3 V and +5 V supplies are used for almost all other hardware components, such as central processing units (CPU), random access memory (RAM), and motherboard circuitry.

## Power Rating
PSUs are designed to ensure optimal system performance by maintaining a power rating that is 40 percent greater than the calculated system load, Power rating is the power consumption drawn from the power main. It’s measured in watts (W).
Because all power output is drawn from a single transformer, the power rating of a PC PSU can range from 250 W to 1000 W.

### Trivia
1. +/-12 V > A) Motorized equipment and electromechanical peripherals such as cooling fans and secondary storage drives such as hard disk drives (HDDs), optical drives, and floppy drives
2. +/-5 > B) The microprocessor, memory, and circuitry of the motherboard and internal peripherals

## Package and Instrument
### Location
The physical elements of a PSU are located near the rear of a PC chassis. A cable connects the PSU to the wall socket (power main). Commonly, a cooling fan is visible next to the power cord connection point. Some PSUs have a power on and off switch in addition to the button commonly found on the front of the chassis.

##### Output Cables
A PSU has output cables that provide power to the system motherboard and other internal peripheral devices.
##### Connectors
1. The internal connectors usually have a: 
	* 20+4-pin connector that connects the PSU to the motherboard
	* 4+4-pin connector used for powering graphical processing
2. The PSU also has other assorted connectors for powering HDDs, optical drives, and other peripherals, including cooling fans, if not provided on motherboard
# Lesson 2 : Install and Remove a Power Supply

## Removing PSU
1. Locate the PSU by following the main power cord to the point at which it connects to the PC tower. Turn Off the main power supply and Disconnect the power cord from the tower, and disconnect all external connections from the tower.
2. After disconnecting all external connections from the tower, open the tower cover panel by removing the retaining screws, and slightly pulling it back toward the rear of the computer tower. The PSU is now visible.
3. Disconnect, The output end of the PSU has several connectors leading to the system motherboard and other devices installed in the tower. Examples include the HDD and cooling fans. Carefully unplug the PSU connections to each device
4. Next Remove any screw for Mounting PSU
5. Safely Remove PSU from the PC

## To install a PSU
1. step 1 is insert the PSU. To do this, locate the PSU slot inside the tower, and insert the new PSU in it. 
2. Step 2 is secure the PSU. To do this, fasten the screws at the back of the tower tightly.
3. Step 3: To connect PSU, connect the PSU outputs to their respective internal devices (motherboard, optical drive, cooling fan, etc.).
4. Step 4: Replace the tower panel on the side of the computer
5. Step 5: Now, connect the power cord between the PSU and the main power source.
6. Step 6: Next, connect any external devices or cables.
7. Test the installation of the PSU by turning on the main power source and pressing the power button on the tower to ensure that the computer turns on.

# Lesson 3 : Troubleshoot a PSU
## Common Issue
Let’s consider symptoms of PSU issues. Common PSU-related issues include:
* No power
* Unrequested restarts
* An unresponsive system
* Failure to detect internal devices (intermittently or permanently)
* Overheating
* Electrical charge on PC case

## Troubleshoot
To investigate a suspected PSU-related issue, you should proceed through this troubleshooting checklist.
1. Check that the connection from the AC power input (from the main) to the PSU is firm. Make sure that the cord is not frayed or broken.
2. Check that the DC power connections inside the PC are firm. Examples include the motherboard, HDD, optical drive, and cooling fans.
3. Reseat and clean the connectors. You might use a non-corrosive cleaner such as Isopropyl rubbing alcohol to clean the connectors.
4. Check for the correct power voltage at various output points using a multimeter tool. 

### Troubleshoot with the Multimeter
Use the multimeter to check output points, or pins, to make sure that the correct voltage is being transmitted. There are multiple pins to check, each with its own required voltage. 
There are other tools available, such as PSU testers that you can use for troubleshooting PSUs. Operating instructions are provided by the manufacturer and vary by model and functionality.Let’s walk through how to use the multimeter to check voltage:
1. Attach the multimeter's black probe to the PSU ground port (also black). This port can be found on the motherboard or the ground socket in any of the available peripheral connectors.
2. Check the voltage of the orange pin, which is known as the power-goodpin. The ideal voltage at power good is +3 V to +6 V. Variations of up to 5 percent are acceptable. However, if larger variations occur, consider replacing the PSU.
3. Next, check the power at other pins, which are color coded on most DC power cables :  
	1. If : The color-coded standard is followed by all manufacturers of PSUs for PCs built on the IBM architecture. Nonetheless, the pins on the male connector of the PSU and the female connector on the motherboard might not be color coded. 
	2. If : the technician is unable to identify them based on color for any reason, the voltages on each connector port are also standard. Diagrams of server PSUs vary among manufacturers, so to determine the pin diagram, check the manual for the PSU per server model.
4. ![[Pasted image 20260916101611.png]]

### Power Good Pin
The power-good pin is P8-1 on an IBM PC/AT, Baby AT and Low Profile eXtension (LPX) PSU motherboard connector. It’s Pin 8 on the Advanced Technology eXtended (ATX) PSU motherboard connector.

To test the power-good voltage: 
1. Connect the black probe of the multimeter to the black wire of the PSU connector (ground connection).
2. Connect the red probe of the multimeter to the orange wire of the PSU connector (power good).
3. Turn on the power supply, and check the reading on the multimeter.The reading should momentarily spike to +3 V or +6 V.

## Troubleshooting Cooling Fan
Cooling fans are critical to PSU operation: they help dissipate heat generated inside the PSU.Cooling fan issues might be diagnosed when a typical system startup is followed by eventual malfunctions or burnout as the PSU circuit and components become warmer as a result of use.Cooling fans should always be checked for unexpected sounds and obstructions. Modern ATX PSUs use brushless DC (BLDC) fans. This has reduced the incidence of mechanical failures. However, electrical issues are not reduced.
