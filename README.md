# 🎲 Lucky Number Game

A small JavaScript game of luck. Enter your name, get a random number from 0 to 12, and see if you win a prize, from cash to chai to a samosa.

The prizes are just for fun. No real money is involved.

## Features

- Takes the player’s name and shows it in uppercase
- Generates a random lucky number from 0 to 12
- Gives a different prize for each winning number
- Uses fun Hinglish messages

## Prizes

| Number | Message |
|:------:|---------|
| 12 | YOU WIN 1000 rupees |
| 10 | 150 rupiya dega ! |
| 9 | 2 rupiya wala chocholate |
| 7 | Global ke canteen mai ek chaiiiiii |
| 2 | You Win 3000 rupees |
| 1 | You Win 500 rupees |
| 0 | You Win ek samosa |
| Any other | Kuch nahi mila, phir se try kare ! |

7 of the 13 possible numbers win, so the chance of winning is about 54%.

## How to Run

The game uses `prompt()`, so it runs in a web browser, not directly in Node.js.

1. Open your browser’s developer tools (`F12`) and go to the **Console** tab.
2. Paste the code and press Enter.
3. Type your name in the popup and check the result in the console.

## Example Output

```
Juwari Name : RAHUL
Lucky Num: 7
Global ke canteen mai ek chaiiiiii
```

## Concepts Used

Variables, arrays, `if / else if` conditions, `Math.random()`, `Math.floor()` and string methods.
