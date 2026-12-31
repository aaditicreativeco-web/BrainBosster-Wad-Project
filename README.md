"# BrainBosster-Wad-Project" 

# 🧠 Brain Booster

A simple memory card matching game made with HTML, CSS and JavaScript.

**Developed by:** Aditi Atul Hendre (Roll No. IT1105)  
**Department:** IT Engineering, Zeal College of Engineering and Research, Pune  
**Academic Year:** 2026-2027

## 1. Introduction

Brain Booster is a browser game that tests and improves memory. The player flips cards two at a time and tries to find all matching pairs.

## 2. Objectives

- Build an interactive game using basic web technologies.
- Practise DOM handling, events and functions in JavaScript.
- Help players improve memory and concentration.

## 3. Features

- 16 cards (8 fruit pairs) in a 4 × 4 grid
- Cards are shuffled in every new game
- Move counter
- Matched pairs turn green
- "You Win!" message at the end
- Restart button

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Structure of the page |
| CSS | Colours, layout and card design |
| JavaScript | Game logic |

## 5. How to Play

1. Click a card to open it.
2. Click a second card.
3. If both match, they stay open and turn green.
4. If not, they close after 0.8 seconds.
5. Match all 8 pairs to win.

## 6. How It Works

1. The fruit emojis are stored in an array called `items`.
2. The array is shuffled using `sort()` with `Math.random()`.
3. A `for` loop creates 16 buttons as cards.
4. `openCard()` shows the card, counts moves and checks for a match.
5. `closeCards()` hides two cards that do not match.

| Variable | Meaning |
|---|---|
| `first`, `second` | The two opened cards |
| `moves` | Number of attempts (one attempt = two cards) |
| `pairs` | Number of pairs found |

## 7. How to Run

1. Download or clone this repository.
2. Open `index.html` in any web browser.

No installation is needed.

## 8. Future Improvements

- Add a timer and best score.
- Add difficulty levels.
- Add sound effects and flip animation.
- Use the Fisher-Yates method for a fairer shuffle.

## 9. Conclusion

Brain Booster shows how HTML, CSS and JavaScript work together to make a fun and useful game. It helped in understanding arrays, loops, conditions, events and timers.




