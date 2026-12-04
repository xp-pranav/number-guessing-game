# 🎯 Number Guessing Game

A fun, interactive, terminal-based **Number Guessing Game** built using Python. Test your guessing skills across three difficulty levels, earn points, and compete for a place on the Top 5 Leaderboard!

---

## 📌 About The Project

The Number Guessing Game is a Python-based console application where players try to guess a randomly generated secret number within a limited number of attempts.

The game offers three difficulty levels, provides hints after every incorrect guess, calculates scores based on performance, and maintains a leaderboard using file handling.

## ✨ Features

- 🎮 **Three Difficulty Levels** – Easy, Medium, and Hard.
- 🎲 **Random Number Generation** – A new secret number is generated every round.
- 💡 **Smart Hints** – Get feedback such as Too High, Too Low, and Very Close.
- 🏆 **Dynamic Scoring System** – Earn points based on remaining attempts and difficulty.
- 📊 **Top 5 Leaderboard** – Displays the highest-scoring players.
- 💾 **File Handling** – Saves player names and scores in a text file.
- 🛡️ **Input Validation** – Handles invalid inputs and out-of-range guesses.

## 🎚️ Difficulty Levels

| Level | Number Range | Attempts | Score Multiplier |
|:---:|:---:|:---:|:---:|
| 🟢 Easy | 1 – 10 | 5 | ×1 |
| 🟡 Medium | 1 – 50 | 7 | ×2 |
| 🔴 Hard | 1 – 100 | 10 | ×3 |

## 🧮 Scoring System

Your score depends on the number of attempts remaining when you guess correctly.

**Formula:**

`Score = Remaining Attempts × 10 × Difficulty Multiplier`

Example:

If you correctly guess the number in Hard mode with 6 attempts remaining:

`Score = 6 × 10 × 3 = 180 Points`

Higher difficulty levels offer greater scoring opportunities!

## 🛠️ Technologies Used

- **Python 3** – Core programming language.
- **Random Module** – Generates random secret numbers.
- **File Handling** – Stores and retrieves leaderboard records.
- **Exception Handling** – Manages invalid inputs and file-related errors.

## 📂 Project Structure

```text
Number-Guessing-Game/
│
├── main.py
├── leaderboard.txt
└── README.md
```

| File | Description |
|---|---|
| `main.py` | Contains the complete game logic. |
| `leaderboard.txt` | Stores player names and scores. |
| `README.md` | Project documentation. |

*Note: `leaderboard.txt` is automatically created when the program saves scores.*

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/xp-pranav/number-guessing-game/tree/main
```

### 2. Navigate to the Project Folder

```bash
cd Number-Guessing-Game
```

### 3. Run the Program

```bash
python main.py
```

If your system uses `python3`:

```bash
python3 main.py
```

### 4. Start Playing!

- Enter your name.
- Select your preferred difficulty.
- Guess the secret number.
- Follow the hints.
- Try to achieve the highest score!

## 🖥️ Sample Gameplay

```text
Welcome to Number Guessing Game!

Enter your name: Pranav

===== NUMBER GUESSING GAME =====
1. Easy 1 - 10 :- You have 5 Guesses
2. Medium 1 - 50 :- You have 7 Guesses
3. Hard 1 - 100 :- You have 10 Guesses

Choose difficulty: 2

Guess the secret number!

Enter your guess: 25
Too High!

Enter your guess: 15
Too Low!

Enter your guess: 20
Congratulations! Correct Guess!

Your Score: 100

===== TOP 5 LEADERBOARD =====
1 Pranav - 100

Thank you for playing!
```

## 🧠 Python Concepts Implemented

This project demonstrates the practical implementation of:

- Variables and Data Types
- Conditional Statements (`if`, `elif`, `else`)
- Loops (`while`, `for`)
- Functions and Return Values
- Lists and List Operations
- Random Number Generation
- Exception Handling (`try`, `except`)
- File Handling (`open`, `read`, `write`, `close`)
- Lambda Functions
- Sorting with `sort()`
- Built-in Functions (`min`, `abs`, `len`)

## 🔮 Future Improvements

- [ ] Add a replay option.
- [ ] Add player ranking statistics.
