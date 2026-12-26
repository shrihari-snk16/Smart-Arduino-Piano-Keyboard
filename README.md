🎹 Smart Arduino Piano Keyboard

An interactive electronic piano keyboard built around the Arduino Nano
(ATmega328P). 

The project brings together musical input, preset-song
playback, and user-created tune recording in one compact embedded
system.
> Developed as an **ENTC Project-Based Learning (PBL) project --
> Semester 3.

✨ Features
The keyboard supports three operating modes:
Manual Play -- Play seven musical notes: C, D, E, F, G, A, and
B.

1.SD Card Player -- Play preset songs stored on a microSD card.
2.Auto Recording & Playback -- Record user-created musical
3.sequences and play them back.

Additional features include:
16×2 LCD with I2C for menu and status information.
Push-button controls for user input and mode selection.
DFPlayer Mini and speaker for audio playback.
Passive buzzer for note generation.

🎬 Project Demonstration Video
Watch the project demonstration to see the three operating modes in action:
▶ Watch the Smart Arduino Piano Keyboard Demo
Replace `YOUR_VIDEO_LINK_HERE` with your shareable video URL.
🧰 Hardware Components
---
Component                           Purpose
---
Arduino Nano (ATmega328P)           Main microcontroller
16×2 LCD with I2C                   Menu and status display
DFPlayer Mini                       Audio and preset-song playback
Passive buzzer                      Musical note output
Push buttons                        User input and control
microSD card                        Stores preset audio files
4Ω, 3W speaker                      Audio output
Resistors, capacitors and power     Supporting circuit components
supply

⚙️ System Overview
The Arduino Nano acts as the central controller. It reads button inputs,
manages the selected operating mode, updates the LCD, and coordinates
the sound-related components.
                 +----------------------+
                 |   Push-Button Inputs |
                 +----------+-----------+
                            |
                            v
+----------------+   +------+-------+   +------------------+
| 16×2 I2C LCD   |<->| Arduino Nano |-->| Passive Buzzer   |
| Menu / Status  |   |  ATmega328P  |   +------------------+
+----------------+   +------+-------+
                            |
                            v
                     +------+-------+
                     | DFPlayer Mini|
                     +------+-------+
                            |
                            v
                     +------+-------+
                     | microSD Card |
                     | & 4Ω Speaker |
                     +--------------+

Conceptual block diagram; refer to the actual circuit and source code
for exact wiring and signal connections.
🕹️ Operating Modes

1. Manual Play
Use the seven musical keys to play notes from C to B.
2. SD Card Player
Select and play preset songs stored on the microSD card through the
DFPlayer Mini and speaker.
3. Auto Recording & Playback
Record a sequence of user-created musical notes and replay the recorded
sequence.
🧠 Concepts Demonstrated

Arduino programming and embedded C/C++ fundamentals
ATmega328P microcontroller-based system design
Push-button input handling
LCD interfacing using I2C
Audio-module and speaker interfacing
Integration of multiple hardware peripherals
Hardware--software integration, testing and troubleshooting

🚀 Getting Started
To reproduce the project:
Gather the hardware components listed above.
Refer to the project circuit diagram and source code for the exact
pin connections.
Assemble the circuit and check the power connections.
Prepare the microSD card with the audio files required by the
project.
Upload the Arduino sketch to the Arduino Nano.
Power the system and use the push buttons and LCD menu to explore
the three modes.
Note: The exact wiring, audio-file naming requirements, library
dependencies, and upload settings should be documented alongside the
source code when those project files are added to this repository.
📁 Suggested Repository Structure

Smart-Arduino-Piano-Keyboard/
├── README.md
├── src/
│   └── piano_keyboard.ino
├── circuit/
│   └── circuit_diagram.png
├── media/
│   └── project_photos/
└── docs/
    └── project_documentation.pdf

The structure above is a suggested organization. Add the folders and
files as they become available.
👥 Team
Shrihari Kulkarni
Aryan Kadam
🎯 Project Outcome
This project provided practical experience in building an interactive
embedded system by combining microcontroller programming, user inputs,
display interfacing, audio playback, and hardware integration.
---
⭐ If you find this project interesting, consider starring the
repository! 
Embedded Systems · Arduino · Electronics ·
Microcontroller Interfacing

