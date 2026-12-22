# Rock Paper Scissors: UI Version 🖱️

The rebuilt version of my game: click a button to play, and watch the score update on the page.
Built for The Odin Project's [Revisiting Rock Paper Scissors lesson](https://www.theodinproject.com/lessons/foundations-revisiting-rock-paper-scissors),
where I turned my [console version](../console-version) into a real interface using DOM manipulation.

**[▶ Play now](https://faizaumatiya.github.io/Rock-Paper-Scissors/ui-version/)** &nbsp;·&nbsp; Built with `html` `css` `javascript`

## Screenshots

| Game start                                  | Gameplay                                 | Game over                                 |
| ------------------------------------------- | ---------------------------------------- | ----------------------------------------- |
| ![Game start](./screenshots/game-start.png) | ![Gameplay](./screenshots/game-play.png) | ![Game over](./screenshots/game-over.png) |

## How to play

1. Click **Rock**, **Paper** or **Scissors**
2. The computer picks at the same time
3. Both choices, the round result and the score appear on the page
4. The first to **5 points** wins the game

## How the page works

- **Buttons and results are created with JavaScript:** `document.createElement()` builds the elements,
  and `appendChild()` adds them to the page
- **One click = one round:** each button has a `click` listener that calls `playRound()` with the player's choice
- **The page updates live:** `textContent` shows the choices, the round result and the running score after every click
- **The game ends at 5 points:** after each round, the code checks if either score has reached 5 and announces the winner

## From console to UI: what I had to change

The game logic stayed almost the same. What changed was how it connects to the player:

|                      | Console version         | UI version                                                         |
| -------------------- | ----------------------- | ------------------------------------------------------------------ |
| **Player's choice**  | Typed into a `prompt()` | Picked with a button click                                         |
| **Showing results**  | `console.log()`         | Text on the page with `textContent`                                |
| **Running the game** | A fixed 5-round loop    | No loop: each click plays one round, and the game ends at 5 points |

Removing the loop was the biggest shift. Instead of the code asking for input, the code now **waits for the player to act**,
which is how most interactive web apps work.

## Challenges I ran into

- Rethinking the game flow without a loop, so that each click drives the game forward
- Making sure the score shows correctly after every round, not only at the end
- Deciding what should happen to the buttons once someone wins

---

← [Back to the main project](../README.md) &nbsp;·&nbsp; Built as part of [The Odin Project](https://www.theodinproject.com/lessons/foundations-revisiting-rock-paper-scissors) Foundations course
