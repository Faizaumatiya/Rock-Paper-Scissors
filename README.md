# Rock Paper Scissors 🪨📄✂️

Play Rock Paper Scissors against the computer. First to 5 points wins!
I built this game twice as part of [The Odin Project](https://www.theodinproject.com/): first as a console game,
then rebuilt it with a clickable interface once I learned DOM manipulation.

**[🎮 Play the UI version](https://faizaumatiya.github.io/rock-paper-scissors/ui-version/)** &nbsp;·&nbsp; Built with `html` `css` `javascript`

![Rock Paper Scissors gameplay](./ui-version/screenshots/gameplay.png)

## Two versions, two stages of learning

| Version                                  | How you play                                                       | What it shows                                                        | Links                                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **[UI version](./ui-version)**           | Click Rock, Paper or Scissors buttons; scores update on the page   | DOM manipulation, event listeners, updating the page with JavaScript | [Play](https://faizaumatiya.github.io/rock-paper-scissors/ui-version/) · [Code](./ui-version)           |
| **[Console version](./console-version)** | Type your choice into browser prompts; results show in the console | JavaScript fundamentals: functions, conditionals, random choices     | [Play](https://faizaumatiya.github.io/rock-paper-scissors/console-version/) · [Code](./console-version) |

## Features (UI version)

- Three buttons to choose Rock, Paper or Scissors
- The computer picks randomly each round
- Shows both choices and the result of every round
- A running score on the page
- Announces the winner when someone reaches 5 points

## What changed between the versions

Rebuilding the same game was the best way to see how much I'd learned:

- **Input:** `prompt()` popups → clickable buttons with `addEventListener()`
- **Output:** `console.log()` → updating the page with `textContent`
- **Structure:** the same game logic (`getComputerChoice`, `playRound`), now connected to the page
  instead of a loop

## What I learned

- Writing reusable functions and passing arguments
- Generating random choices with `Math.random()`
- Using `if...else` to decide the winner of each round
- Keeping track of state (scores) with variables
- Creating and updating HTML elements with JavaScript
- Responding to user clicks with event listeners
- Debugging in the browser console

## Run it locally

```bash
git clone https://github.com/Faizaumatiya/rock-paper-scissors.git
cd rock-paper-scissors/ui-version
# open index.html in your browser
```

---

Built by [Faiza Umatiya](https://github.com/Faizaumatiya) as part of
[The Odin Project](https://www.theodinproject.com/lessons/foundations-rock-paper-scissors) Foundations course.
