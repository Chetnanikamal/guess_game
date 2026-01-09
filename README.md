# 🎯 Number Guessing Game (Python)

A simple and fun **Python Number Guessing Game** where the computer randomly selects a number between **1 and 100**, and the player tries to guess it.

---

## 📌 How the Game Works

- The program generates a random number between **1 and 100**
- The user enters guesses from the keyboard
- After each guess, the program gives feedback:
  - 📉 Too low
  - 📈 Too high
- The game continues until the correct number is guessed
- The total number of attempts is displayed at the end

---

## 🧠 Game Logic

- Uses Python’s built-in `random` module
- Uses a `while True` loop to keep the game running
- Validates input to ensure the number is between **1 and 100**

---

## 🧪 Code Example

```python
import random

secret_number = random.randint(1, 100)
attempts = 0

print("🎯 Welcome to the Number Guessing Game!")
print("🔢 I'm thinking of a number between 1 and 100.")
print("👉 Try to guess it!\n")

while True:
    guess = int(input("Enter your guess: "))
    attempts += 1

    if guess >= 1 and guess <= 100:
        if guess < secret_number:
            print("📉 Too low! Try again.\n")
        elif guess > secret_number:
            print("📈 Too high! Try again.\n")
        else:
            print("🎊 Congratulations!")
            print(f"✅ You guessed the number {secret_number} in {attempts} attempts.")
            break
    else:
        print("❌ Invalid input! Please enter a valid number.\n")
