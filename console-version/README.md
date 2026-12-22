# Rock Paper Scissors: Console Version ⌨️

The first version of my game, played entirely in the browser's developer console.
Built for The Odin Project's [Rock Paper Scissors lesson](https://www.theodinproject.com/lessons/foundations-rock-paper-scissors)
to practise core JavaScript before learning DOM manipulation.

**[▶ Play here](https://faizaumatiya.github.io/Rock-Paper-Scissors/console-version/)** &nbsp;·&nbsp; Built with `html` `javascript`

## How to play

1. Open the [live link](https://faizaumatiya.github.io/Rock-Paper-Scissors/console-version/)
2. Open the console: **F12** (Windows) or **Cmd + Option + J** (Mac)
3. Refresh the page. A popup asks for your choice
4. Type **rock**, **paper** or **scissors** (capitals don't matter)
5. Play 5 rounds. The final winner is announced in the console

## What it looks like

```
You chose: rock | Computer chose: scissors
You win this round! Rock beats Scissors
Score: You 1 - Computer 0
...
🏆 Final result: You win the game 3 - 2!
```

## How the code is organised

The game is split into small functions, each with one job:

| Function                     | What it does                                                    |
| ---------------------------- | --------------------------------------------------------------- |
| `getComputerChoice()`        | Uses `Math.random()` to pick rock, paper or scissors            |
| `getHumanChoice()`           | Asks the player for their choice with `prompt()`                |
| `playRound(human, computer)` | Compares the two choices, logs the result and updates the score |
| `playGame()`                 | Runs 5 rounds and announces the final winner                    |

## Edge cases handled

- **Any capitalisation works:** `Rock`, `ROCK` and `rock` are all accepted, using `.toLowerCase()`
- **Ties:** if both pick the same thing, nobody gets a point
- **Scores live inside `playGame()`,** so every new game starts from 0 - 0

## Challenges I ran into

- Keeping the score variables where every round could update them
- Understanding why the game only starts on page load, and why you need to refresh to play again
- Reading my own `console.log` messages to find where my logic went wrong

---

← [Back to the main project](../README.md) &nbsp;·&nbsp; See the [UI version](../ui-version) for the clickable game
