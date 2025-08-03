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



# ESC(Electric Speed Control)

# Servo motor

# Brushless motor

