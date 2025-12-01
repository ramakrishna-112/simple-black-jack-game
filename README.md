Simple Blackjack Game 🎴

A beginner–friendly Blackjack game built using JavaScript, HTML, and CSS.
The player draws random cards, and the goal is to get a sum close to 21 without going over.
This project was created for learning basic DOM manipulation, arrays, functions, conditional statements, and user interaction in JavaScript.

🕹️ How the Game Works

The game starts when the player clicks the Start Game button.

Two random cards are drawn initially.

The player can draw an additional card by clicking New Card.

The goal is to reach 21.

If the sum goes above 21, the player loses.

If the sum becomes exactly 21, the player gets Blackjack and wins.

✨ Features

Generates random cards using Math.random()

Dynamic UI updates with JavaScript DOM manipulation

Tracks player status (alive, blackjack, out of game)

Uses push() to add cards to the array and loops to render them

📌 JavaScript Concepts Used
Concept	Description
Variables	Used to store game state values
Functions	Game logic split into reusable functions
Arrays	To store drawn cards
If/else Conditions	For game status and decision-making
DOM Manipulation	Updating text and UI elements
Math.random() & Math.floor()	Generate random cards
Boolean values	Track alive and blackjack states
💡 Game Logic
function startGame() { ... }
function newCard() { ... }
function renderGame() { ... }
function getRandomCard() { ... }


getRandomCard() simulates drawing from a deck.

Face cards (Jack, Queen, King) count as 10

Ace counts as 11

renderGame() updates UI messages and card list

newCard() draws another card only if player is still active

🧪 Example Output
Cards: 10 7
Sum: 17
Do you want to draw a new card?

🚀 How to Run

Download or clone the project files

Open index.html in your browser

Click Start Game to begin playing

📂 Project Structure
📁 Blackjack
 ├── index.html
 ├── style.css
 └── index.js
 |__ images
 
🤝 Contributions

Feel free to fork this repository and improve the UI, add chips betting, animations, or sound effects.

📄 License

This project is open-source and free to use for learning purposes.
