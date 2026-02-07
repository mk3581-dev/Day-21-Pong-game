# 🏓 Pong Game (Python Turtle)

A classic **Pong Game** built using **Python** and the **Turtle Graphics** module.  
This project is part of **Day 22 – Angela Yu’s 100 Days of Code (Python Bootcamp)** and focuses on Object-Oriented Programming, collision detection, and game loops.

---

## 🎮 Game Preview

- Two-player Pong game
- Smooth paddle movement
- Ball collision with walls and paddles
- Score tracking system
- First to keep scoring wins 😄

---

## 🧠 Concepts Used

- Object-Oriented Programming (OOP)
- Python Turtle module
- Game loop (`while` loop)
- Collision detection
- Screen event listeners (`onkey`)
- Classes & objects
- Coordinate system

---

## 🗂️ Project Structure

pong-game/
│
├── main.py # Main game loop
├── paddle.py # Paddle class
├── ball.py # Ball movement and collision logic
├── scoreboard.py # Score display and update
└── README.md # Project documentation


---

## 🕹️ Controls

| Player | Key | Action |
|------|-----|--------|
| Left Paddle | `W` | Move Up |
| Left Paddle | `S` | Move Down |
| Right Paddle | `Up Arrow` | Move Up |
| Right Paddle | `Down Arrow` | Move Down |

---

## ⚙️ Requirements

- Python 3.x  
- Turtle module (comes pre-installed with Python)

---

## ▶️ How to Run the Game

1. Clone this repository or download the files:
   ```bash
   git clone https://github.com/your-username/pong-game.git
Navigate to the project folder:

cd pong-game
Run the game:

python main.py
🧩 How the Game Works
The ball starts moving automatically.

When the ball hits:

Top/Bottom wall → it bounces back

Paddle → direction changes and speed increases slightly

Left/Right edge → opponent scores a point

Scoreboard updates in real-time.

🚀 Future Improvements
Single-player mode (AI paddle)

Sound effects

Game over screen

Difficulty levels

Speed control

📚 Learning Outcome
By completing this project, you learn:

How real games manage movement and collisions

How to structure a project using OOP

How to use Turtle effectively for animations

How a game loop works internally

🙌 Acknowledgements
Dr. Angela Yu – 100 Days of Code: Python Bootcamp

Inspired by the original Atari Pong Game

⭐ If You Like This Project
Give it a ⭐ on GitHub and feel free to fork or improve it!

Happy Coding! 🚀
