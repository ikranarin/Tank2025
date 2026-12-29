# Tank2025 🚗💥

Tank2025 is a **JavaFX-based 2D tank battle game** where the player controls a tank, navigates through a maze-like map, and fights enemy tanks.

The game includes enemy AI, shooting mechanics, score tracking, player lives, explosion effects, and a start/pause system.

<p align="center"><img src="docs/gameplay.gif" width="594" alt="Tank2025 gameplay: the yellow player tank fighting white enemy tanks"></p>

---

## 🎮 Gameplay

The player controls a yellow tank and must survive while destroying enemy tanks.

Enemy tanks move randomly around the map and shoot bullets toward the player. The player gains points by destroying enemy tanks while avoiding enemy bullets and collisions.

The game ends when the player loses all lives.

---

## 🕹 Controls

| Key | Action |
|----|----|
| ↑ ↓ ← → | Move the tank |
| X | Shoot / Start the game |
| P | Pause the game |
| R | Restart the game |
| ESC | Exit the game |

---

## ⚙ Features

- JavaFX based 2D tank game
- Player tank movement and rotation
- Enemy tanks with simple AI
- Bullet shooting system
- Collision detection
- Player lives system
- Score tracking
- Tank explosion effects
- Enemy respawn system
- Start screen with animation
- Pause and restart functionality
- Tank animation while moving

---

## 🧠 Enemy Behavior

Enemy tanks:

- Move in random directions
- Change direction every few seconds
- Shoot bullets in the direction they are facing
- Respawn after being destroyed

---

## 🗺 Map System

The game uses a **grid-based tile system**.

- Tile size: `18px`
- Walls are generated using a map matrix
- Tanks and bullets check collisions with map tiles

---

## 🛠 Technologies Used

- Java
- JavaFX
- AnimationTimer
- Object-Oriented Programming (OOP)
- Collision Detection

---

## 🚀 How to Run

### From the command line

You need **JDK 17 or newer** and the **JavaFX 21 SDK**. JavaFX is not part of the JDK, so download the SDK for your platform from [gluonhq.com/products/javafx](https://gluonhq.com/products/javafx/) and unzip it.

```bash
git clone https://github.com/ikranarin/Tank2025.git
cd Tank2025

# Path to the "lib" folder of the JavaFX SDK you unzipped
export PATH_TO_FX=/path/to/javafx-sdk-21.0.5/lib

# Compile
javac --module-path "$PATH_TO_FX" --add-modules javafx.controls -encoding UTF-8 -d out src/Main.java

# Run
java --module-path "$PATH_TO_FX" --add-modules javafx.controls -cp out:src Main
```

`src` has to be on the classpath because the images and the font are loaded from there. On Windows, use `;` instead of `:` in the classpath (`-cp "out;src"`).

These steps were tested on Linux with JDK 21 and JavaFX 21.0.5.

### From an IDE

Open the project in **IntelliJ IDEA** or **Eclipse**, mark `src` as the source folder, add the JavaFX SDK as a library, put `--module-path /path/to/javafx-sdk/lib --add-modules javafx.controls` in the VM options, and run `Main.java`.

---

## 👩‍💻 Author

**Ikra Narin Soran**

Computer Engineering Student interested in software development, game programming, and autonomous systems.

GitHub:  
https://github.com/ikranarin
