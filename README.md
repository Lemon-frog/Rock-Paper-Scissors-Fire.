<div align="center">

# 🔥 Rock-Paper-Scissors + Fire

### An upgraded Java Swing game

**Rock-Paper-Scissors + Fire** is a fun, interactive Java desktop game that expands the classic Rock-Paper-Scissors rules with a fourth choice: **Fire**.

![Java](https://img.shields.io/badge/Java-Swing-orange?logo=openjdk&logoColor=white)
![Java](https://img.shields.io/badge/Language-Java-red?logo=openjdk&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-NetBeans-1B6AC6)

</div>

## ✨ Features

- 🪨 Rock, 📄 Paper, ✂️ Scissors, and 🔥 Fire choices
- 💻 Random computer-generated moves
- 💬 Interactive `JOptionPane` dialogs
- 📈 Round-by-round score tracking
- 🔁 Replay option after every round
- 🏆 Final winner announcement
- ✅ Input validation for unsupported choices

## 🎮 Game Rules

| Choice | Beats |
|:------:|:------|
| **Rock** 🪨 | Scissors ✂️ and Fire 🔥 |
| **Paper** 📄 | Rock 🪨 |
| **Scissors** ✂️ | Paper 📄 |
| **Fire** 🔥 | Paper 📄 and Scissors ✂️ |

Matching choices result in a tie.

## 🧰 Built with

- **Java** for game logic
- **Java Swing** and `JOptionPane` for the graphical interface
- **NetBeans** as the recommended IDE
- Random move generation using `Math.random()`

## 🚀 Getting started

### Prerequisites

- Java Development Kit (JDK) 8 or newer
- A Java IDE such as NetBeans, IntelliJ IDEA, or Eclipse

### Run the project

1. Clone or download the repository:

```bash
git clone https://github.com/Lemon-frog/Rock-Paper-Scissors-Fire..git
cd Rock-Paper-Scissors-Fire.
```

2. Open the project in your Java IDE.
3. Run `RockPaperScissors.java`.

Alternatively, compile and run it from the terminal:

```bash
javac src/main/java/com/jv/rockpaperscissors/RockPaperScissors.java
java -cp src/main/java com.jv.rockpaperscissors.RockPaperScissors
```

## 🕹️ How to Play

1. Enter **Rock**, **Paper**, **Scissors**, or **Fire**.
2. The computer randomly chooses one of the four moves.
3. Review the round result and updated score.
4. Choose whether to play another round or finish the game.
5. View the final scores and overall winner.

## 📁 Project structure

```text
src/main/java/com/jv/rockpaperscissors/
└── RockPaperScissors.java    Main game logic and Swing dialogs
```

## 🎓 Learning purpose

This project was created to practice Java fundamentals, including:

- Conditional statements
- Loops
- Random number generation
- Score tracking
- User input handling
- Simple Swing dialog interfaces

## 💡 Future improvements

- Player-versus-player mode
- Sound effects and animations
- A modern JavaFX interface
- Persistent game statistics
- Improved score and round displays

## 👤 Author

**Jose Victor Siong**
