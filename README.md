# ⚡ Analog Calculator

A hardware-based analog calculator that performs arithmetic operations — **addition, subtraction, multiplication, and radication (square root)** — using purely analog circuitry built around op-amp configurations. Operations are selected automatically following **BODMAS** precedence, with user input received wirelessly via a Bluetooth-connected mobile app.

---

## 📖 Overview

This project bridges analog electronics with digital control. Instead of computing results digitally, all core arithmetic is performed by **op-amp circuits** (LM358) using resistor networks, diodes, and voltage sources. An **Arduino** microcontroller acts as the orchestrator — it receives a mathematical expression from a mobile app over **Bluetooth (HC-05)**, parses it according to BODMAS rules (brackets, orders/radication, division/multiplication, addition/subtraction), routes operands to the appropriate analog circuit, reads back the result, and chains operations until the final answer is obtained.

### Key Highlights

- **Pure analog computation** — arithmetic results come from voltage levels, not digital ALU operations
- **BODMAS-compliant expression parsing** — full support for operator precedence and nested parentheses
- **Wireless input** — expressions are entered on a mobile app and transmitted via Bluetooth
- **LTspice-verified circuits** — each operation has a validated SPICE simulation

---

## 🏗️ Architecture

```
┌──────────────┐    Bluetooth     ┌──────────────┐    Analog I/O    ┌────────────────────┐
│  Mobile App  │ ──── HC-05 ────▶ │   Arduino    │ ◀─────────────▶ │  Analog Circuits   │
│  (User I/O)  │                  │  (Parser &   │                  │  ┌──────────────┐  │
└──────────────┘                  │  Controller) │                  │  │   Addition    │  │
                                  └──────────────┘                  │  │  Subtraction  │  │
                                                                    │  │ Multiplication│  │
                                                                    │  │  Radication   │  │
                                                                    │  └──────────────┘  │
                                                                    └────────────────────┘
```

1. **Mobile App** → User types a math expression (e.g., `(3+5)*2`)
2. **HC-05 Bluetooth Module** → Wirelessly transmits the expression to the Arduino
3. **Arduino (Parser)** → Breaks down the expression following BODMAS, identifies operands and operator for each step
4. **Analog Circuit** → Receives operand voltages, performs the operation in hardware, returns the result voltage
5. **Arduino** → Reads the analog result, substitutes it back into the expression, and repeats until done

---

## 📂 Project Structure

| File | Description |
|------|-------------|
| `Inverting_Adder_and_Buffer_Amplifier.asc` | LTspice schematic for the **addition** circuit — inverting summing amplifier followed by a unity-gain buffer to restore polarity |
| `Subtraction.asc` | LTspice schematic for the **subtraction** circuit — difference amplifier configuration using two LM358 op-amp stages |
| `Multiplication.asc` | LTspice schematic for the **multiplication** circuit — multi-stage log-antilog multiplier using LM358 op-amps with 1N4148 diodes |
| `kind of interfacing.txt` | Arduino source code (C++) — expression parser, BODMAS evaluator, Bluetooth communication handler, and analog circuit interface |
| `Analog-Calculator-main.zip` | Archived copy of the project |

---

## 🔧 Circuit Details

All circuits use **LM358 dual op-amps** with **±15 V** supply rails and **4.32 kΩ** precision resistors (1% tolerance, 0.1 W).

### Addition — Inverting Adder + Buffer

- **Stage 1**: Inverting summing amplifier (U1) — adds two input voltages and inverts the result
- **Stage 2**: Unity-gain inverting buffer (U2) — restores correct polarity
- Uses equal-value feedback resistors (R = 4.32 kΩ) for unity gain per input

### Subtraction — Difference Amplifier

- **Stage 1**: Inverting amplifier (U1) — inverts one operand
- **Stage 2**: Summing amplifier (U2) — adds the original operand with the inverted one, producing the difference
- Input voltage source V1 provides the minuend; the circuit topology handles sign inversion

### Multiplication — Log-Antilog Method

- **Logarithmic stages** (U1, U2): Use 1N4148 diodes in the feedback path to compute `log(V)` of each operand
- **Summing stage** (U3): Adds the two logarithmic outputs → `log(A) + log(B)`
- **Antilog stages** (U4, U5): Convert the sum back via diode-based exponentiation → `A × B`
- Additional resistor network with a bias voltage (V13 = 0.5172 V) for calibration

### Radication (Square Root)

- Handled by the same log-antilog architecture — computes `log(V)/2` and applies antilog
- Controlled through the Arduino's expression parser (operator: `r`)

---

## 🧮 Expression Parser (BODMAS Engine)

The Arduino firmware in `kind of interfacing.txt` implements a complete expression evaluator:

### `exp_maker(String s)`
Preprocesses the input expression to ensure all numeric operands are in a consistent **fixed-width format** (`XX.XX`), padding with leading zeros where necessary.

### `exp_solver(String s)`
Evaluates a flat (no parentheses) expression by scanning for operators in **BODMAS order**:

1. **`r`** — Radication (square root) — highest precedence
2. **`*`** — Multiplication
3. **`+`** — Addition
4. **`-`** — Subtraction — lowest precedence

For each operation:
- Extracts the two operands from the fixed-width string
- Sends operand values to the analog circuit via Serial
- Waits for the circuit's analog result
- Substitutes the result back into the expression string
- Repeats until only a single value remains

### `loop()` — Main Execution
- Receives the expression from the HC-05 module via `Serial1`
- Handles **parentheses** by recursively extracting innermost bracket groups, solving them via `exp_solver()`, and substituting results back
- Outputs the final answer over Serial

---

## 🛠️ Hardware Components

| Component | Quantity | Purpose |
|-----------|----------|---------|
| LM358 Dual Op-Amp | 5+ | Core computation (addition, subtraction, multiplication, radication) |
| 4.32 kΩ Resistors (1% tolerance) | 10+ | Feedback and input resistors for precise gain control |
| 1N4148 Diodes | 3 | Logarithmic / antilogarithmic conversion for multiplication |
| Arduino (Mega/Due recommended) | 1 | Expression parsing, circuit control, Bluetooth communication |
| HC-05 Bluetooth Module | 1 | Wireless expression input from mobile app |
| ±15 V Dual Power Supply | 1 | Op-amp supply rails |
| Breadboard / PCB | — | Circuit assembly |
| Jumper Wires | — | Connections |

---

## 🚀 Getting Started

### Prerequisites

- **LTspice** — to open and simulate the `.asc` circuit files ([download](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html))
- **Arduino IDE** — to compile and upload the firmware
- A **Bluetooth terminal app** on your mobile device (e.g., Serial Bluetooth Terminal for Android)

### Running the Simulations

1. Open any `.asc` file in LTspice
2. Modify the input voltage sources (`V11`, `V12`, `V1`, etc.) to set your operand values
3. Run the `.op` (operating point) simulation
4. Inspect node voltages to verify the computed result

### Uploading the Firmware

1. Open `kind of interfacing.txt` in the Arduino IDE (rename to `.ino` if needed)
2. Select your board (Arduino Mega recommended for dual Serial ports — `Serial` + `Serial1`)
3. Upload to the Arduino
4. Connect the HC-05 module to `Serial1` (TX1/RX1 pins)
5. Wire the analog circuits to the Arduino's analog I/O pins

### Using the Calculator

1. Pair your phone with the HC-05 module
2. Open a Bluetooth terminal app
3. Send a mathematical expression, e.g.:
   ```
   (03.50+02.00)*04.00
   ```
4. The Arduino parses the expression, routes each operation to the analog hardware, and returns the final result

> **Note:** Operands should be formatted as `XX.XX` (two-digit integer part, two-digit decimal part). The `exp_maker` function auto-pads simpler inputs, but explicit formatting ensures accuracy.

---

## 📐 Simulation Tool

All `.asc` files are **LTspice IV** schematics (Version 4). They use:
- `OpAmps\lm358` — built-in LTspice op-amp model
- `1N4148` — built-in diode model
- `.op` directive — DC operating point analysis

---

## 📄 License

This project is open source. Feel free to use, modify, and distribute.

---

## 🤝 Contributing

Contributions are welcome! Some ideas for improvement:

- [ ] Add a **division** circuit (log-antilog with subtraction)
- [ ] Design a **PCB layout** for the analog circuits
- [ ] Build a dedicated **mobile app** with a calculator UI
- [ ] Add **DAC/ADC interfacing** for more precise operand transfer
- [ ] Implement **error handling** for out-of-range voltages

---

<p align="center">
  <em>Bringing analog computing into the modern age — one op-amp at a time.</em>
</p>
