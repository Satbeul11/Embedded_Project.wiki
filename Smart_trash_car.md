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


# ESC(Electric Speed Control)

# Servo motor

# Brushless motor

# MOSFET

# Transistor

# Inductor

# Capacitor

