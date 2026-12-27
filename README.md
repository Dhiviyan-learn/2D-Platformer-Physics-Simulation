# 🎮 2D Platformer Physics Simulation

A C++ project demonstrating fundamental 2D game physics concepts, including gravity, velocity, jumping mechanics, ground collision, and multiple platform collision detection.

## 📌 Project Overview

This project explores how physics works in a basic 2D platformer game. It simulates player movement using gravity and velocity and demonstrates how a player jumps, falls, and lands on different platforms.

The main objective is to understand and implement fundamental physics principles used in game development.

## 🎯 Objectives

- Implement gravity and vertical velocity.
- Develop basic jumping mechanics.
- Simulate continuous physics updates.
- Detect ground collisions.
- Implement multiple platform collision detection.
- Understand player movement and landing behavior.
- 🎥 Gameplay Demo
Watch my C++ 2d game in action:https://drive.google.com/file/d/1LIQuYusiVCoaBOPdjquy924DYT4huixD/view?usp=drivesdk

## ⚙️ Technologies Used

- **Programming Language:** C++
- **Concepts:** Object-Oriented Programming, Structures, Vectors, Loops and Conditional Statements.
- **Physics:** Gravity, Velocity, Jump Mechanics and Collision Detection.

## 🧩 Features

- Player position and movement.
- Gravity-based falling.
- Jump functionality.
- Ground collision detection.
- Multiple platform support.
- Platform landing detection.
- Console-based physics simulation.

## 🎮 Controls

| Key | Action |
|---|---|
| A | Move Left |
| D | Move Right |
| J | Jump |
| S | Wait / Update Physics |
| Q | Quit |

## 🧮 Physics Concepts

### 1. Gravity

Gravity accelerates the player downward.

```cpp
velocityY += gravity * dt;
```

### 2. Velocity

Velocity determines how quickly the player moves vertically.

```cpp
y += velocityY * dt;
```

### 3. Jump Mechanics

Jumping applies an upward velocity to the player.

```cpp
velocityY = jumpStrength;
```

### 4. Collision Detection

The program checks horizontal overlap and vertical landing to determine whether the player has landed on a platform.

## 🚀 How to Run

1. Clone or download this repository.
2. Open the project in a C++ compiler.
3. Compile the source code.
4. Run the executable.
5. Use the keyboard controls to test the physics simulation.

### Compile using g++

```bash
g++ main.cpp -o platformer
```

### Run

```bash
./platformer
```

On Windows:

```bash
platformer.exe
```

## 📸 Screenshots and Demo

Screenshots and a demonstration video will be added after testing the project.

## 📚 Learning Outcomes

Through this project, I learned:

- How gravity affects player movement.
- How velocity changes over time.
- How jumping mechanics work.
- How to detect ground and platform collisions.
- How to use C++ structures and vectors.
- How physics concepts are applied in game development.

## 👨‍💻 Author

Developed as part of my internship learning activities.

## 📌 Project Status

**Completed:** Basic C++ physics simulation.

**Future Improvements:**
- Graphical player animation.
- Real-time keyboard input.
- Improved platform collision handling.
- Multiple-level gameplay.

---

⭐ If you find this project interesting, feel free to explore the code!
