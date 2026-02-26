# 🎮 ORTquestra - Logisim Rhythm Game

**ORTquestra** is an interactive rhythm game developed in **Logisim**. The project simulates a hardware-based gaming console where players must interact with falling blocks on a LED display, manage scores, and use memory functions to record their performance.

## 🕹️ Game Modes

- **Random Mode:** Blocks fall randomly on a 4-column LED matrix. The player must press the corresponding button when the block reaches the target line to score points.
- **Recording Mode:** Allows the player to save their inputs into the **RAM memory** during a session.
- **Playback Mode:** The system retrieves stored data from the RAM to reproduce a previously recorded game session.

## 🧠 Technical Features

- **Finite State Machine (FSM):** Controls the game flow (Menu, Play, Record, Playback) and manages the LED indicators.
- **LED Matrix Display:** A visual interface where game blocks are rendered frame by frame.
- **Memory Management:** Integration of **RAM** and **Controlled Buffers** to store and retrieve game data without signal conflicts.
- **Binary Scoring System:** A real-time counter that tracks and displays the player's performance.
- **Timer System:** A countdown mechanism (2 minutes) that limits the session duration.

## 🛠️ How to Run

1. **Download Logisim:** Ensure you have [Logisim 2.7.1](http://www.cburch.com/logisim/) or compatible.
2. **Clone the Repo:**
   ```bash
   git clone https://github.com/lconde-dev/ortquestra-logisim-game.git
```
3. Open the Circuit: Launch Logisim and open circuit/Obl.circ.

4. Play: Enable "Ticks" (Ctrl+K) and use the interactive buttons to navigate the menu.

Developed by Lucas Conde as part of the "Arquitectura de Sistemas" course at ORT University.