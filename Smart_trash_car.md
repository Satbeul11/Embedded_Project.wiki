This is related to how this project's electric part's works and I'd like to study about the electric.

# Voltage Converter
1. Linear Regulator (e.g., 7805):

Simple but inefficient (excess energy becomes heat).

Example: Input 12V ➝ Output 5V, rest is heat.

2. Switching Regulator (Buck Converter):

High efficiency.

Uses fast on/off switches (transistors) + inductor & capacitor to stabilize lower voltage.

Common in RC for powering microcontrollers or sensors safely.

<img width="550" height="322" alt="image" src="https://github.com/user-attachments/assets/f4421738-086b-4636-9e87-79d2b59903fe" />

* Inside the components

## Transistor
A transistor is an electronic component used to switch or amplify electrical signals.
In a buck converter, it acts like a high-speed switch that turns on and off very rapidly.

* Two common types
- BJT(Bipolar Junction Transistor) : Current-based
- MOSFET(Metal-Oxide-Semiconductor) : Voltage-based(most common in buck converter)

https://www.youtube.com/watch?v=rkbjHNEKcRw

🔹 3. Structure of a MOSFET:
Gate (G) – Control terminal. When voltage is applied here, the switch turns ON.

Drain (D) – Where current flows out.

Source (S) – Where current enters.

When voltage is applied to the Gate, current flows from Source to Drain.
No gate voltage = switch is OFF.

<img width="320" height="158" alt="image" src="https://github.com/user-attachments/assets/876b523f-1a22-4088-9add-b25f9eeed5eb" />


🔹 4. Role in a Buck Converter:
The transistor turns ON and OFF rapidly (thousands of times per second).

This switching allows energy to pass into the inductor in controlled pulses.

It's controlled by a PWM signal (Pulse Width Modulation).

Here's why we use a switching method (with MOSFET) in a buck converter:

✅ 1. Efficiency
Switching (ON/OFF) wastes very little power.

When the MOSFET is ON, it acts like a wire (low resistance → low heat).

When OFF, no current flows → no power loss.

So, almost all energy goes to the output.

⚠️ 2. Why not linear control?
A linear regulator drops voltage by burning it as heat.

Example: from 12V to 5V with 1A = (12V–5V)×1A = 7W of heat!

Inefficient for high-current systems like RC cars.

⚡ 3. PWM + Inductor = Lower Voltage
The MOSFET switches input ON/OFF very fast.

The inductor smooths this pulse into lower, stable DC voltage.

The duty cycle (ON-time %) sets how much voltage gets through.

✅ Correct Summary:
MOSFET doesn’t create the PWM signal.

A PWM controller (like Arduino, Pi, or IC) sends the PWM signal to the MOSFET’s Gate.

The MOSFET acts as a switch: ON during PWM "high", OFF during PWM "low".

🔄 What Happens:
PWM signal tells MOSFET when to connect/disconnect input voltage.

This creates a pulsed DC (not true AC) going to the inductor.

The inductor and capacitor smooth the pulses into lower, steady DC voltage.

So:
PWM controls → MOSFET switches → Inductor smooths → Output DC ✅

Yes — a PWM signal is a type of voltage signal.

❌ No — the MOSFET does not turn OFF when voltage exceeds 5V.
In a buck converter, the MOSFET doesn’t monitor voltage directly. Instead:

✅ How it works:
PWM controller decides how long the MOSFET stays ON or OFF.

It adjusts the duty cycle to make the average output voltage equal ~5V.

If output voltage rises too high (e.g., >5V), the controller:

Shortens ON-time of the MOSFET (less energy flows)

If output voltage drops too low:

Lengthens ON-time (more energy flows)

🔹 How does the MOSFET "know" if PWM is high or low?
The Gate pin of the MOSFET receives the PWM voltage signal.

If PWM is HIGH (e.g., 5V or 3.3V) → MOSFET turns ON.

If PWM is LOW (0V) → MOSFET turns OFF.

So, the MOSFET switches based on voltage at its Gate.

✅ The MOSFET switches very fast using the PWM signal.
But:

❌ Lowering frequency does NOT reduce the voltage.
Instead, the key is the PWM’s duty cycle, not frequency.

<img width="650" height="446" alt="image" src="https://github.com/user-attachments/assets/0564b707-ead5-423a-8b2d-55eb2522914e" />

<img width="320" height="158" alt="image" src="https://github.com/user-attachments/assets/e45ad961-3be0-4caa-b7d1-4eb8e2ddc9ee" />

<img width="199" height="253" alt="image" src="https://github.com/user-attachments/assets/d53b304e-d834-4544-a057-2ab029abb31d" />


## Inductor
🔄 What is an Inductor?
An inductor is a coil of wire that stores energy in a magnetic field when current flows through it.

📌 Key properties:
Opposes sudden change in current

It resists fast changes: if current tries to rise or fall quickly, it "pushes back."

Stores energy

Energy is stored as a magnetic field:
E = ½·L·I²
(L = inductance, I = current)

⚙️ In a buck converter:
MOSFET ON:

Current flows into inductor → magnetic field builds → energy stored.

MOSFET OFF:

Inverter keeps pushing current forward (through diode)

Releases stored energy to the load.

🔁 When MOSFET is OFF:
The inductor resists sudden stop in current.

Its magnetic field collapses, releasing energy.

This causes a voltage spike in the reverse direction (from inductor to load).

That spike reverses polarity across the diode, making it forward-biased.

🔁 How does the inductor store energy?
When current flows through a coil (inductor), it creates a magnetic field around it.

The longer and stronger the current, the more magnetic energy is stored.

This energy is not lost, but held in the magnetic field while current flows.

🧲 What type of energy is stored?
The inductor converts electrical energy (from current) into magnetic potential energy.

Formula:
E = ½ · L · I²
where:
L = inductance (in henries, H)
I = current (A)

<img width="704" height="465" alt="image" src="https://github.com/user-attachments/assets/783b3a44-a2e9-493a-942b-f83172a2f5ab" />

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/0831d0f7-5b02-4d53-ac8c-76ea76a43665" />

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/dcdce693-f2c0-4f95-9506-1bc204a54923" />

Inductance is the tendency of an [electrical conductor](https://en.wikipedia.org/wiki/Electrical_conductor) to oppose a change in the [electric current](https://en.wikipedia.org/wiki/Electric_current) flowing through it.

* Faraday's law of induction
- magnetic field > electric current

<img width="430" height="377" alt="image" src="https://github.com/user-attachments/assets/604751bc-faf9-40c9-851a-7dca0540d155" />

In [electromagnetism](https://en.wikipedia.org/wiki/Electromagnetism), Faraday's law of induction describes how a changing [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field) can induce an [electric current](https://en.wikipedia.org/wiki/Electric_current) in a [circuit](https://en.wikipedia.org/wiki/Electric_circuit). This phenomenon, known as [electromagnetic induction](https://en.wikipedia.org/wiki/Electromagnetic_induction), is the fundamental operating principle of [transformers](https://en.wikipedia.org/wiki/Transformer), [inductors](https://en.wikipedia.org/wiki/Inductor), and many types of [electric motors](https://en.wikipedia.org/wiki/Electric_motor), [generators](https://en.wikipedia.org/wiki/Electrical_generator) and [solenoids](https://en.wikipedia.org/wiki/Solenoid).

<img width="500" height="789" alt="image" src="https://github.com/user-attachments/assets/b973da6a-a853-4e6e-a5d7-bd8b8bbf5336" />

* Lenz's law
Lenz's law states that the direction of the [electric current](https://en.wikipedia.org/wiki/Electric_current) [induced](https://en.wikipedia.org/wiki/Electromagnetic_induction) in a [conductor](https://en.wikipedia.org/wiki/Electrical_conductor) by a changing [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field) is such that the magnetic field created by the induced current opposes changes in the initial magnetic field. It is named after physicist [Heinrich Lenz](https://en.wikipedia.org/wiki/Heinrich_Lenz), who formulated it in 1834.[[1]](https://en.wikipedia.org/wiki/Lenz%27s_law#cite_note-1)

⚡ Faraday’s Law (Cause):
Describes how voltage (EMF) is generated when magnetic field changes.

Formula:
EMF = –dΦ/dt
(Φ = magnetic flux)

It tells us: Changing magnetic field = induces voltage.

🧲 Lenz’s Law (Direction):
Describes which direction the induced voltage/current will flow.

It opposes the change that caused it (like resistance).

That’s why Faraday’s law has a negative sign (–) — it comes from Lenz’s Law.

## Capacitor
⚡ What is a capacitor?
A capacitor stores electric energy as an electric field between two plates.

It charges when voltage is applied.

It discharges when supplying energy to the circuit.

🧰 In a buck converter:
The capacitor is placed at the output.

It smooths the voltage, reducing ripple from PWM switching.

It stores charge during MOSFET ON-time, and releases it during OFF-time.

📉 What is ripple?
Ripple is the small up-and-down fluctuation in output voltage.

Caused by switching (PWM) and inductor energy delay.

Capacitance is the ability of a circuit or component, typically a capacitor, to store electrical energy in the form of an electric charge.

⚡ How does a capacitor store electric energy?
A capacitor has two metal plates with an insulator (dielectric) between them.

When voltage is applied:

Electrons build up on one plate (negative).

The other plate loses electrons (becomes positive).

This creates an electric field between the plates.

The energy is stored in that electric field.

- E = 1/2 * C * V^2
E = stored energy(joules)
C = capacitance(farads)
V = voltage(volts)

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/2dd2bf9b-53ca-4063-8985-b6bba94cf79a" />

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/2f7f569b-929d-4adc-b482-296fc34c8194" />

- Relation between electric and energy

- Formula

* E = V * I * t

E = energy (J)
V = voltage(V)
I = current(A)
t = time(sec)

? how to reduce the ripple voltage?
to protect the raspi.

In [electrical engineering](https://en.wikipedia.org/wiki/Electrical_engineering), a capacitor is a device that stores [electrical energy](https://en.wikipedia.org/wiki/Electrical_energy) by accumulating [electric charges](https://en.wikipedia.org/wiki/Electric_charge) on two closely spaced surfaces that are insulated from each other. The capacitor was originally known as the condenser,[[1]](https://en.wikipedia.org/wiki/Capacitor#cite_note-duff-1) a term still encountered in a few compound names, such as the [condenser microphone](https://en.wikipedia.org/wiki/Condenser_microphone). It is a [passive](https://en.wikipedia.org/wiki/Passivity_(engineering)) [electronic component](https://en.wikipedia.org/wiki/Electronic_component) with two [terminals](https://en.wikipedia.org/wiki/Terminal_(electronics)).

## resistor
* Ohm's law
V = I * R
V = voltage
I = current
R = resist

<img width="900" height="610" alt="image" src="https://github.com/user-attachments/assets/a3d92963-3c23-4692-8dca-74353eac135d" />

🔄 Operation Cycle
MOSFET ON:

Power flows from input → inductor → load

Inductor stores energy

Capacitor charges

MOSFET OFF:

Inductor releases energy → through diode → load

Capacitor supports load during this time

Repeats rapidly (kHz speed)

🔑 Output voltage ≈ Input voltage × Duty cycle

## PWM controller
🧠 What makes DC into PWM?
A PWM controller (or microcontroller) takes steady DC voltage and creates a PWM signal using logic circuits or software.

✅ Devices that generate PWM:
1. Microcontrollers (e.g., Arduino, Raspberry Pi)

Use timers and software to output PWM from DC input

2. PWM controller ICs (e.g., TL494, SG3525)

Hardware-based chips used in buck converters

3. ESC (Electronic Speed Controller)

In RC cars, it generates PWM for motors

- AC voltage transform > transformer

https://www.youtube.com/watch?v=W6NOV6b8kxs

# ESC(Electric Speed Controller)
<img width="1920" height="730" alt="image" src="https://github.com/user-attachments/assets/177f197b-d159-4a94-8eb1-a6b27067fc50" />

The electronic speed controller (ESC) is an essential part of an electric propulsion system’s hardware. It acts like the brain of the system by telling the motor how fast to go based on data signals it receives from the flight controller.

For smaller applications like drones and RC vehicles, this controller has the name ‘ESC’, whereas for larger manufacturing applications it may be called an electronic control unit, inverter, or motor controller.

## How Does an ESC Work
The role of the ESC is to act as the regulating middleman between the battery and the electric motor. It controls the rotation of the motor by delivering timed electric signals that are translated into changes in speed. It uses the direct current from the battery coupled with a switch system to achieve an alternating three-phase current that is sent to the motor.

There are several signal delivery protocols that are used to convey throttle information from the remote controller to the ESC. Each protocol has a slightly different performance, the most common ones being PWM, Oneshot, Multishot and Dshot. 

## Three-phase current
Three-phase electric power (abbreviated 3ϕ[[1]](https://en.wikipedia.org/wiki/Three-phase_electric_power#cite_note-1)) is a common type of [alternating current](https://en.wikipedia.org/wiki/Alternating_current) (AC) used in [electricity generation](https://en.wikipedia.org/wiki/Electricity_generation), [transmission](https://en.wikipedia.org/wiki/Electric_power_transmission), and [distribution](https://en.wikipedia.org/wiki/Electric_power_distribution).[[2]](https://en.wikipedia.org/wiki/Three-phase_electric_power#cite_note-2) It is a type of [polyphase system](https://en.wikipedia.org/wiki/Polyphase_system) employing three wires (or four including an optional neutral return wire) and is the most common method used by [electrical grids](https://en.wikipedia.org/wiki/Electrical_grid) worldwide to transfer power.

Three-phase electrical power was developed in the 1880s by several people. In three-phase power, the voltage on each wire is 120 degrees [phase shifted](https://en.wikipedia.org/wiki/Phase_shift) relative to each of the other wires. Because it is an AC system, it allows the voltages to be easily stepped up using [transformers](https://en.wikipedia.org/wiki/Transformer) to high voltage for transmission and back down for distribution, giving high efficiency.

* Electric conductor
In [physics](https://en.wikipedia.org/wiki/Physics) and [electrical engineering](https://en.wikipedia.org/wiki/Electrical_engineering), a conductor is an object or type of [material](https://en.wikipedia.org/wiki/Material) that allows the flow of [charge](https://en.wikipedia.org/wiki/Electric_charge) ([electric current](https://en.wikipedia.org/wiki/Electric_current)) in one or more directions.

One key difference between single-phase vs. three-phase is that a three-phase power supply better accommodates higher loads. Single-phase power supplies are most commonly used when typical loads are lighting or heating, rather than large electric motors.

### Single-phase vs. three-phase power
One other important difference between 3-phase power vs. single phase power is the consistency of the delivery of power. Because of the peaks and dips in voltage, a single-phase power supply simply does not offer the same consistency as a three-phase power supply. A three-phase power supply delivers power at a steady, constant rate.

Comparing single-phase vs. three-phase power, three-phase power supplies are more efficient. A three-phase power supply can transmit three times as much power as a single-phase power supply, while only needing one additional wire (that is, three wires instead of two). Thus, three-phase power supplies, whether they have three wires or four, use less conductor material to transmit a set amount of electrical power than do single-phase power supplies.

source : wikipedia & Fluke

https://www.youtube.com/watch?v=c9gm_NL7KyE

## ESC Components
Within the ESC there are a number of important components, including the microcontroller, gate driver and MOSFETs (figure 3), as well as the battery eliminator circuit and device manager adapter in some cases.

<img width="2029" height="663" alt="image" src="https://github.com/user-attachments/assets/ae45fcf3-06e6-4962-9a5e-d81e148dc5ca" />

## Microcontroller (MCU)
The microcontroller plays three key roles in the ESC’s operation: 1) housing the firmware that interprets the signal from the controller and feeds it in a control loop, 2) keeping track of the motor’s position in order to ensure smooth acceleration, 3) sending pulses to the gate driver to achieve the desired command

## Gate driver
The gate driver’s job is to act as the middleman between the controller and the gate of the MOSFETs. Upon receiving a low-voltage signal from the microcontroller, the gate driver amplifies the signal and delivers a high-voltage signal to the MOSFETs. The driver has lower resistance than the microcontroller so can deliver higher current, which also amplifies the speed of the signal. This allows for faster switching and lower heat production. Some ESCs have insulation optical chips between the low voltage microcontroller and the high voltage transistors. Manufacturers may call those ESCs Opto-ESCs.

## MOSFET
The Metal Oxide Semiconductor Field Effect Transistors or MOSFETs are the switches that strategically deliver power to the motor. The ESC has six of these transistors and each wire from the motor is connected to two of them. The MOSFETs receive signals from the microcontroller then deliver power to the motor so that each of its coils is in one of three phases: high voltage, low voltage, or off/ grounded

## Battery Eliminator Circuit(BEC)
ESCs often have a built-in battery eliminator circuit (BEC), which doesn't eliminate the need for a battery, but acts as a voltage regulator to eliminate the need for a separate battery for on-board electronics. The power going through the BEC is dropped to a lower voltage, usually 5 V, which safely powers the throttle receiver and any other devices on board (figure 5).

<img width="2538" height="722" alt="image" src="https://github.com/user-attachments/assets/fc588cce-69b1-4c45-bca8-36bfa7074323" />

## ESC Protocols
The ESC protocol is essentially the language that the flight controllers use to communicate with the ESC. They use unique signal patterns as a way of conveying throttle information while varying the speed of the signal to vary the motor’s rotation speed.

## Common ESC Protocols
Prior to 2015, PWM was the only ESC protocol commercially used by small UAVs. Since then, several new protocols have been created and it is common for hardware developed after 2017 to support all or most of them.

The most commonly used protocols include Oneshot125, Oneshot42, Multishot, and Dshot300, Dshot600 and Dshot1200. The Oneshot and Multishot protocols use analog signals like PWM, whereas Dshot (Digital shot) uses a digital signal.

Analog protocols require calibration to ensure that the oscillators (clocks) in the flight controller and ESC are synced, while digital protocols do not require this step. Without this calibration, your drone might not respond as expected due to the ESC misinterpreting the length of signals. 

## DShot
Dshot1200 is the fastest protocol, delivering 1,200,000 bits of data per second. Dshot1200 has a fixed signal length of just 13 μs, which is almost twice as fast as Multishot, the next fastest protocol, with a 25 μs signal length (figure 8). While Dshot1200 is impressively fast, some say the difference between Dshot600 and Dshot1200 is negligible in practice.


<img width="2393" height="911" alt="image" src="https://github.com/user-attachments/assets/88ee8b76-cb77-4613-a1ea-02e99cbfca34" />


## ESC for Brushless Motors
As we’ve learned, the role of the ESC is to deliver power from the battery to the motor in a controlled manner. If you input 50% throttle on the controller, the ESC will deliver 50% ‘power’ to the motor. What is ‘power’ depends on the firmware used. Some will use the average voltage sent to the motor, others use the speed target, and some use a mix of both.

On one end, the ESC has two wires to connect to the battery, a red (positive) wire and a black (negative) wire (figure 11). On the other end are three wires that connect the ESC to the brushless motor. If the motor spins in the wrong direction after connecting it to the ESC, switching any two of the wires will make it spin in the right direction. The final extension connects to the throttle receiver, which is powered by the BEC.

source : https://www.tytorobotics.com/blogs/articles/what-is-an-esc-how-does-an-esc-work?srsltid=AfmBOopmXotDepY3l4p_1bW1xUEO-uDFPdci1e3EAz36Xb1_CVbeFPJK

<img width="831" height="405" alt="image" src="https://github.com/user-attachments/assets/78232656-f6cc-4125-bff2-8b438aa6d123" />

# Servo motor
A servo motor (servomotor) is a highly specialized motor designed for precise control of rotary or linear motion. It’s a rotational or translational motor that employs a feedback mechanism to ensure exact positioning, typically using a control signal that dictates the motor’s movement to a desired position. This mechanism allows for precise control of various components, making servo motors crucial in applications where precise positioning and smooth motion are required.

## How Does a Servo Motor Work?
At the heart of every servo motor lies its ability to precisely control the position of its output shaft. This is accomplished through a sophisticated interaction between several key components the servo motor consists of:

Control Signal: This is the starting point of the servo motor’s operation. It is an electric signal sent by the controller, specifying the desired position or movement. The signal is typically a variable-width pulse, known as pulse width modulation (PWM), which encodes the target position.

Motor and Gear Mechanism: Once the control signal is received, the servo motor’s internal circuitry powers the motor to move towards the desired position. The motor is often connected to a gearbox to increase torque and control the output shaft’s precise movement and speed.

Feedback System: Integral to the servo’s accuracy is its feedback system, which continually monitors the current position of the motor’s output shaft. This is typically done using sensors like potentiometers or encoders.

Error Correction: The real magic happens in the servo’s controller circuit. It continuously compares the feedback signal from the motor’s current position to the setpoint (the desired position from the control signal). If there is a discrepancy (an error signal), the controller adjusts the power output to the motor, correcting the position until the feedback matches the setpoint.

## What Are the Core Components of a Servo Motor?
Servo motors are made up of several key components, each crucial for the motor’s precise operation. Understanding these components provides insight into how servo motors deliver exceptional performance in automation and control applications.

Motor (AC or DC): This is the primary source of mechanical power in the servo system. Whether AC or DC, the type of motor affects the motor’s application, with AC typically used for higher speed and power applications and DC favored for finer control. It determines the motor’s suitability for either high-power or precision-control applications.

Control Circuit: Often considered the brain of the servo motor, this component processes incoming signals from the controller and outputs commands to the motor. It determines the position, speed, and torque based on the received inputs. Plus, it ensures that the motor operates exactly as directed by the input signals.
Potentiometer: Found mainly in simpler or smaller servo systems, this sensor provides basic feedback on the position of the motor shaft, helping maintain control accuracy.

Motor Shaft: This is the rotating component that transmits mechanical power from the motor to the application. It is directly linked to the output, performing the desired actions.

Servo Drive: The [servo drive](https://www.a-m-c.com/servo-drive-basics/) acts as the intermediary between the motor and the control system. It receives control signals and supplies the motor with the necessary power to achieve the desired movement, adjusting the voltage and current as needed based on feedback.

Drive Gears: These are crucial for amplifying the torque output by the motor, thereby allowing precise movements. The gears are connected to the motor shaft and help in adjusting the mechanical advantage according to the requirements.
Servo Amplifier: This component boosts the signals from the control circuit, ensuring that they are strong enough to drive the motor effectively.

Encoder: Encoders are advanced feedback devices that provide detailed information about the motor shaft’s position or speed to the control circuit. They can be either incremental, offering relative position data, or absolute, providing specific positional information at any time.

Resolver: Similar to encoders but more robust, resolvers are used to provide position feedback in environments where precision and durability are required, such as in high-temperature or high-vibration settings.

Power Supply: Servo motors require a dedicated power supply to provide the electrical energy necessary for operation. The specifications of this supply depend on whether it’s an AC or DC servo motor.
Cooling System: Depending on their application and environment, some servo motors include cooling systems to prevent overheating, which can affect performance and longevity.

source : https://www.a-m-c.com/servomotor/

## Mechanism
A servomotor is a [closed-loop](https://en.wikipedia.org/wiki/Closed-loop_controller) servomechanism that uses position feedback (either linear or rotational position) to control its motion and final position. The input to its control is a signal (either analog or digital) representing the desired position of the output shaft.

source : wikipedia

<img width="700" height="375" alt="image" src="https://github.com/user-attachments/assets/c08797d9-b61c-4e2a-9e76-46d297cd6160" />

## How does a servo motor work?
A servo motor is an electromechanical device that produces torque and speed based on the current and voltage supplied. A servo motor operates as part of a closed-loop controller, providing torque and speed as commanded by a [servo controllers](https://www.a-m-c.com/servo-controls/) that uses a feedback device to close the loop.

The feedback device provides information such as current, speed, or position to the servo controller, which adjusts the motor action depending on the commanded parameters.

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/c62e22eb-81fa-4deb-ad23-0f2f5d091c56" />

source : https://www.theengineeringchoice.com/what-is-servo-motor/

https://www.youtube.com/watch?v=ditS0a28Sko&t=4s

# Brushless motor
A brushless DC electric motor (BLDC), also known as an electronically commutated motor, is a [synchronous motor](https://en.wikipedia.org/wiki/Synchronous_motor) using a [direct current](https://en.wikipedia.org/wiki/Direct_current) (DC) [electric](https://en.wikipedia.org/wiki/Electric) power supply. It uses an electronic [controller](https://en.wikipedia.org/wiki/Control_system) to switch DC currents to the motor [windings](https://en.wikipedia.org/wiki/Windings), producing magnetic fields that effectively rotate in space and which the permanent magnet rotor follows. The controller adjusts the phase and amplitude of the current pulses that control the [speed](https://en.wikipedia.org/wiki/Speed) and [torque](https://en.wikipedia.org/wiki/Torque) of the motor. It is an improvement on the mechanical [commutator](https://en.wikipedia.org/wiki/Commutator_(electric)) (brushes) used in many conventional electric motors.

source : wikipedia

These motors provide a higher output power density, torque, and rotational speed capabilities compared to brushed motors

---
https://www.renesas.com/en/support/engineer-school/brushless-dc-motor-01-overview?srsltid=AfmBOoq345Kjg20ioYRKLMYvd5zFhdRAvddkiuEek9IMgplGKTBryxLQ

<img width="420" height="380" alt="image" src="https://github.com/user-attachments/assets/28c748d7-85b6-4cba-b688-2dc346ef4a96" />

# AWG(American wire gauge)
American Wire Gauge (AWG) is a [logarithmic](https://en.wikipedia.org/wiki/Logarithm) [stepped](https://en.wikipedia.org/wiki/Step_function) [standardized](https://en.wikipedia.org/wiki/Standardization) [wire gauge](https://en.wikipedia.org/wiki/Wire_gauge) system used since 1857, predominantly in [North America](https://en.wikipedia.org/wiki/North_America), for the diameters of round, solid, nonferrous, [electrically conducting](https://en.wikipedia.org/wiki/Electrical_resistivity_and_conductivity) [wire](https://en.wikipedia.org/wiki/Electrical_wiring). Dimensions of the wires are given in [ASTM](https://en.wikipedia.org/wiki/ASTM_International) standard B 258.[[1]](https://en.wikipedia.org/wiki/American_wire_gauge#cite_note-astmb258-1) The cross-sectional area of each gauge is an important factor for determining its [current-carrying capacity](https://en.wikipedia.org/wiki/Ampacity).