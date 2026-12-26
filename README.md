🎹 Smart Arduino Piano Keyboard

An interactive Smart Electronic Piano Keyboard developed using Arduino Nano (ATmega328P), featuring three operating modes: Manual Play, SD Card Music Player, and Auto Recording & Playback.

This project combines microcontroller programming, audio interfacing, user-input handling, and hardware-software integration to create a compact electronic musical instrument.

ENTC Project-Based Learning (PBL) – Semester 3

---

✨ Features

- 🎵 Manual Piano Play: Play seven musical notes (C, D, E, F, G, A, B).
- 💾 SD Card Music Player: Play preset songs stored on a microSD card.
- ⏺️ Auto Recording & Playback: Record and replay user-created musical sequences.
- 📟 LCD Interface: 16×2 I2C LCD for displaying menus and system information.
- 🔊 Audio Output: DFPlayer Mini and speaker integration.
- 🎛️ Push-Button Controls: Interactive user input and mode selection.

---

🎬 Project Demonstration

Watch our Smart Arduino Piano Keyboard in action! 🎹

Experience all three operating modes:

- 🎵 Manual Piano Play
- 💾 SD Card Music Player
- ⏺️ Auto Recording & Playback

▶️ "Watch Project Demonstration Video" (YOUR_VIDEO_LINK_HERE)

---

🧰 Hardware Components

Component| Description
Arduino Nano| ATmega328P microcontroller
DFPlayer Mini| Audio playback module
16×2 LCD with I2C| Display interface
Push Buttons| User input controls
Passive Buzzer| Musical note generation
microSD Card| Audio file storage
4Ω, 3W Speaker| Audio output
Supporting Components| Resistors, wires and power supply

---

⚙️ System Architecture

The Arduino Nano acts as the central controller, processing user inputs, managing operating modes, updating the LCD, and coordinating the audio-related components.
             +-------------------+
             |   Push Buttons    |
             +---------+---------+
                       |
                       v
+-------------+  +-----+------+  +----------------+
| 16×2 I2C LCD|<->| Arduino   |->| Passive Buzzer |
|             |  | Nano      |  +----------------+
+-------------+  | ATmega328P|
                 +-----+------+
                       |
                       v
                +------+------+
                | DFPlayer    |
                | Mini        |
                +------+------+
                       |
                       v
                +------+------+
                | microSD Card|
                | & Speaker   |
                +-------------+

Conceptual system architecture. Refer to the actual circuit for exact wiring.

---

🎹 Operating Modes

1. Manual Play Mode

Allows users to play seven musical notes (C, D, E, F, G, A, B) using push buttons.

2. SD Card Player Mode

Plays preset musical tracks stored on a microSD card through the DFPlayer Mini audio module.

3. Auto Recording & Playback Mode

Allows users to record their own musical sequences and replay the recorded tunes.

---

## 🎬 Project Demonstration

Watch our Smart Arduino Piano Keyboard in action! 🎹

Experience all three operating modes:

- 🎵 Manual Piano Play
- 💾 SD Card Music Player
- ⏺️ Auto Recording & Playback

▶️ [Watch Project Demonstration](https://raw.githubusercontent.com/shrihari-snk16/Smart-Arduino-Piano-Keyboard/refs/heads/main/Smart%20Arduino%20Based%20Electronics%20Piano.mp4)

💻 Technologies & Concepts

- Arduino Programming
- Embedded C/C++
- ATmega328P Microcontroller
- Digital Input/Output
- I2C Communication
- LCD Interfacing
- Audio Module Interfacing
- Hardware-Software Integration
- Embedded System Design
- Circuit Testing and Troubleshooting

---

🚀 Getting Started

1. Gather all the required hardware components.
2. Assemble the circuit according to the project circuit diagram.
3. Connect the LCD, push buttons, DFPlayer Mini, buzzer, and speaker.
4. Prepare the microSD card with the required audio files.
5. Upload the Arduino program to the Arduino Nano.
6. Power on the system and explore all three operating modes.

Refer to the actual source code for pin configurations, library dependencies, and audio-file requirements.

---

🎯 Project Outcomes

Through this project, we gained practical experience in:

- Designing an interactive embedded system.
- Programming Arduino-based microcontrollers.
- Interfacing multiple electronic peripherals.
- Integrating audio playback and user-input systems.
- Understanding hardware-software communication.
- Testing, debugging, and troubleshooting electronic circuits.

---

👥 Project Team

- Shrihari Kulkarni
- Aryan Kadam

---

⭐ Acknowledgement

Developed as part of the Electronics and Telecommunication Engineering (ENTC) Project-Based Learning (PBL) curriculum.

If you find this project interesting, don't forget to ⭐ star this repository!

Built with ❤️ and Arduino.

---

Domain: Embedded Systems | Arduino | Electronics | Microcontroller Interfacing
