# MCT423 – Single-Arduino Robotic Car Movement Control

## 1. Project overview

This project demonstrates a simple **input-and-output control system** using one Arduino Uno in Proteus.

Four pushbuttons represent the movement commands of a robotic car:

- **Forward**
- **Left**
- **Right**
- **Stop**

The Arduino reads the pushbuttons as digital inputs. Based on the command detected, it controls four LEDs that represent the car's movement indicators.

> This is a movement-indication simulation. The LEDs represent the selected movement command; the circuit does not drive actual motors.

## 2. Components used

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Uno | 1 | Reads button inputs and controls LED outputs |
| Pushbuttons | 4 | Select forward, left, right, or stop |
| Red LEDs | 4 | Display the selected movement pattern |
| 220 Ω resistors | 4 | Limit current through the LEDs |
| Ground (GND) terminals | As required | Provide a common 0 V reference |

## 3. Pin connections

The pin assignments below describe the intended arrangement for this project.

### Pushbutton inputs

| Arduino digital pin | Button command | Meaning |
|---|---|---|
| D5 | Forward | Select forward movement |
| D4 | Left | Select left movement |
| D3 | Right | Select right movement |
| D2 | Stop | Stop command |

Each pushbutton connects its input pin to GND when pressed. With this arrangement, the Arduino code should use `INPUT_PULLUP`:

- Button released → `HIGH` (1)
- Button pressed → `LOW` (0)

This is called **active-LOW input logic**. The input reads LOW when the button is pressed because the button connects the pin to ground.

### LED outputs

| Arduino digital pin | LED | Purpose |
|---|---|---|
| D11 | LED 4 (top LED in the schematic) | Output bit 1 |
| D10 | LED 3 | Output bit 2 |
| D9 | LED 2 | Output bit 3 |
| D8 | LED 1 (bottom LED in the schematic) | Output bit 4 |

Each LED has a 220 Ω series resistor. The other side of each LED returns to the common GND connection.

**Important:** The four LED branches and the four button connections must share the Arduino circuit's GND reference. In Proteus, ground symbols on the same net name (`GND`) are electrically common even if they are drawn in different places.

## 4. How the output logic works

The four LEDs form a four-bit output pattern. In the truth table below, the bit order is:

**D11, D10, D9, D8** — from the top LED branch to the bottom LED branch in the schematic.

- `1` means the Arduino output is HIGH and the corresponding LED is ON.
- `0` means the Arduino output is LOW and the corresponding LED is OFF.

| Button pressed | Movement command | D11 | D10 | D9 | D8 | Output pattern |
|---|---|---:|---:|---:|---:|---|
| D5 | Forward | 1 | 1 | 1 | 1 | **1111** |
| D4 | Left | 1 | 0 | 1 | 0 | **1010** |
| D3 | Right | 0 | 1 | 0 | 1 | **0101** |
| D2 | Stop | 0 | 0 | 0 | 0 | **0000** |

The patterns are deliberately different so that each movement command can be identified from the LEDs.

### Why does pressing D2 (Stop) leave the output at `0000`?

The Stop command instructs the Arduino to set **all four LED outputs LOW**. Therefore, the output pattern is:

`0 0 0 0`

If the LEDs were already OFF, pressing Stop will not produce a new visible change: the outputs were already `0000`, and they remain `0000`. That is the expected behaviour.

If a movement pattern was active before Stop was pressed, the Stop command should change that pattern to `0000`, turning all four LEDs OFF.

### What changes when D5, D4, or D3 is pressed?

- **D5 – Forward:** all four output bits become `1`, producing `1111`.
- **D4 – Left:** the output becomes `1010`; the first and third LED outputs are HIGH.
- **D3 – Right:** the output becomes `0101`; the second and fourth LED outputs are HIGH.
- **D2 – Stop:** all output bits become `0`, producing `0000`.

## 5. Proteus simulation observations

The screenshots below document the four button tests. The small red and blue square markers shown beside wires in Proteus are digital-state indicators; they are not the LED light itself. The output pattern should be read from the HIGH/LOW state of the four LED output nets and from whether the LED models are illuminated.

### Test 1 – Forward (D5)

Expected output: **1111**

All four LED output pins are HIGH.

![Forward button pressed](assets/01-forward-button-pressed.png)

### Test 2 – Left (D4)

Expected output: **1010**

The first and third output bits are HIGH; the second and fourth are LOW.

![Left button pressed](assets/02-left-button-pressed.png)

### Test 3 – Right (D3)

Expected output: **0101**

The second and fourth output bits are HIGH; the first and third are LOW.

![Right button pressed](assets/03-right-button-pressed.png)

### Test 4 – Stop (D2)

Expected output: **0000**

All four LED output pins are LOW. If the LEDs were already OFF, pressing Stop will appear to make no further change.

![Stop button pressed](assets/04-stop-button-pressed.png)

## 6. Arduino program logic

The program follows the same sequence for every command:

1. Configure D5, D4, D3 and D2 as button inputs.
2. Configure D11, D10, D9 and D8 as LED outputs.
3. Read the button states using `digitalRead()`.
4. Identify which command button is pressed.
5. Write the required four-bit pattern to the LED pins using `digitalWrite()`.
6. When Stop is selected, write `LOW` to all four LED pins.

Because the buttons are wired to GND and use `INPUT_PULLUP`, the condition for a pressed button is `digitalRead(buttonPin) == LOW`, not `HIGH`.

The output pattern is separate from the input reading: the button tells the Arduino **which command was selected**, and the LED pins show **the result of that command**.

## 7. How to test the project

1. Open the circuit in Proteus and start the simulation.
2. Press the Forward button connected to D5. Confirm the output pattern is `1111`.
3. Release it, then press the Left button connected to D4. Confirm `1010`.
4. Release it, then press the Right button connected to D3. Confirm `0101`.
5. Press the Stop button connected to D2. Confirm `0000`.
6. Press Stop while the output is already `0000`. The LEDs should remain OFF because the output state has not changed.

For a clean test, press one button at a time. If two buttons are pressed together, the result depends on the priority rules in the Arduino program.

## 8. Key learning outcomes

This project demonstrates:

- Digital input reading with pushbuttons.
- Digital output control using LEDs.
- Active-LOW button logic with `INPUT_PULLUP`.
- Mapping input commands to output bit patterns.
- The relationship between a truth table and a practical circuit.
- How an Arduino implements a basic input-process-output control system.

## 9. Project scope

This is the **single-Arduino version** of the robotic-car control assignment. A separate extension uses two Arduino boards, with one board handling the button inputs and the other handling the LED outputs. The two-board version is a distinct stage and is not part of this circuit.

---

**Course:** MCT423 – Input and Output Control  
**Simulation software:** Proteus  
**Controller:** Arduino Uno  
**Project:** Single-Arduino Robotic Car Movement Control
