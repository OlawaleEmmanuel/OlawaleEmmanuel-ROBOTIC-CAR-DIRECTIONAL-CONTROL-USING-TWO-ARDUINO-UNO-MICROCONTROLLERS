# MCT423 – Robotic Car Input and Output Control Using Two Arduino Uno Boards

## Project overview
This project demonstrates a distributed input/output control system using two Arduino Uno microcontroller boards. Four pushbuttons connected to the first Arduino select a movement command. The first board transmits that command to the second Arduino through UART serial communication. The second Arduino receives the command and controls four LEDs to display the corresponding movement pattern.

The LEDs represent the commands of a robotic car. This simulation demonstrates control logic; it does **not** drive physical motors.

## Project objectives
- Interface pushbuttons with a microcontroller.
- Read digital inputs using the Arduino internal pull-up resistors.
- Establish serial communication between two microcontrollers.
- Decode received commands and control digital outputs.
- Demonstrate how separate microcontrollers can cooperate in a control system.

## Components
| Component | Quantity |
|---|---:|
| Arduino Uno | 2 |
| Pushbuttons | 4 |
| LEDs | 4 |
| 220 Ω resistors | 4 |
| Ground terminals and connecting wires | As required |

## System architecture
1. **Arduino 1 – Input/transmitter:** reads the pushbuttons and sends one-character commands.
2. **Arduino 2 – Receiver/output:** receives the commands and updates the LED outputs.

## Pin assignments

### Arduino 1 – pushbuttons
| Function | Arduino pin |
|---|---:|
| Forward | D5 |
| Left | D4 |
| Right | D3 |
| Stop | D2 |

Each pushbutton is wired between its assigned digital input and GND. The program uses `INPUT_PULLUP`, so a pressed button reads `LOW` and a released button reads `HIGH`. No external pull-up resistor is required.

### Arduino 2 – LEDs
| LED | Arduino pin |
|---|---:|
| LED 1 | D11 |
| LED 2 | D10 |
| LED 3 | D9 |
| LED 4 | D8 |

Each LED is connected to its output pin through a 220 Ω series resistor. The LED cathode is connected to GND.

## Serial communication wiring
| Arduino 1 | Arduino 2 |
|---|---|
| TX, D1 | RX, D0 |
| GND | GND |

The boards use a baud rate of **9600 bits per second**. The two boards must share a common ground. In Proteus, GROUND terminals placed on the same ground net are electrically common.

**Upload note:** Because the hardware serial pins D0 and D1 are used for inter-board communication, disconnect the TX-to-RX link temporarily if it interferes with uploading a sketch. Reconnect it after uploading both programs.

## Command protocol and LED logic
| Pushbutton command | Character sent | LED 1 | LED 2 | LED 3 | LED 4 |
|---|---|---|---|---|---|
| Forward | `F` | ON | ON | ON | ON |
| Left | `L` | ON | OFF | ON | OFF |
| Right | `R` | OFF | ON | OFF | ON |
| Stop / no button pressed | `S` | OFF | OFF | OFF | OFF |

The transmitter checks the stop button first, followed by forward, left, and right. If more than one button is pressed simultaneously, the first matching condition in the program is selected. Stop therefore has the highest priority.

## How the system works
1. The user presses a pushbutton connected to Arduino 1.
2. Arduino 1 reads the digital input.
3. The program maps the input to `F`, `L`, `R`, or `S`.
4. Arduino 1 sends the character through its TX pin.
5. Arduino 2 receives the character on its RX pin.
6. The receiver interprets the character and sets the four LED outputs.
7. When all buttons are released, the transmitter selects the stop command and all LEDs turn OFF.

## Software and simulation
- **Proteus Design Suite:** circuit construction and simulation.
- **Arduino IDE:** editing and compiling the Arduino sketches, if used.

## Project files
- `Arduino1_Input_Transmitter.ino` – pushbutton input and serial transmitter.
- `Arduino2_Output_Receiver.ino` – serial receiver and LED output.
- `MCT423-Input-Output-Control-Revised.docx` – project report.

## Testing
Test each input separately and confirm that the LED pattern matches the command table. Also release all buttons and confirm that the stop pattern is displayed. The supplied screenshots document the Proteus circuit and different LED states observed during simulation.

## Conclusion
The project demonstrates digital input acquisition, UART communication, command decoding, and digital output control using two Arduino Uno boards. It provides a practical example of a simple distributed control architecture relevant to robotics, automation, and mechatronics engineering.

**Course:** MCT423 – Input and Output Control  
**Project:** Robotic Car Directional Control Using Two Arduino Uno Boards  
**Student:** Borire Olawale Emmanuel
