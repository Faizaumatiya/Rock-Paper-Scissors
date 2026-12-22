# Rock Paper Scissors 🪨📄✂️

Play Rock Paper Scissors against the computer!
I built this game twice as part of [The Odin Project](https://www.theodinproject.com/): first as a
[console game](https://www.theodinproject.com/lessons/foundations-rock-paper-scissors), then rebuilt it with a
[clickable interface](https://www.theodinproject.com/lessons/foundations-revisiting-rock-paper-scissors)
once I learned DOM manipulation.

## 🎮 Play it

| Version                | How you play                                                      | Live game                                                                             | Code                           | Odin lesson                                                                                                         |
| ---------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| 🖱️ **UI version**      | Click Rock, Paper or Scissors buttons. First to 5 points wins     | **[▶ Play now](https://faizaumatiya.github.io/Rock-Paper-Scissors/ui-version/)**      | [View code](./ui-version)      | [Revisiting Rock Paper Scissors](https://www.theodinproject.com/lessons/foundations-revisiting-rock-paper-scissors) |
| ⌨️ **Console version** | Type your choice into popups; results show in the browser console | **[▶ Play now](https://faizaumatiya.github.io/Rock-Paper-Scissors/console-version/)** | [View code](./console-version) | [Rock Paper Scissors](https://www.theodinproject.com/lessons/foundations-rock-paper-scissors)                       |

> **Playing the console version:** open the link, press **F12** (or **Cmd + Option + J** on Mac) to open the Console tab, then refresh the page to start.

![Rock Paper Scissors gameplay](./ui-version/screenshots/game-over.png)

## What changed between the versions

Rebuilding the same game was the best way to see how much I'd learned:

- **Input:** `prompt()` popups → clickable buttons with `addEventListener()`
- **Output:** `console.log()` → updating the page with `textContent`
- **Result:** a game anyone can play, no developer tools needed

## What I learned

- Writing reusable functions and passing arguments
- Generating random choices with `Math.random()`
- Using `if...else` to decide the winner of each round
- Keeping track of scores with variables
- Creating and updating HTML elements with JavaScript
- Responding to clicks with event listeners
- Debugging in the browser console

## Run it locally

```bash
git clone https://github.com/Faizaumatiya/Rock-Paper-Scissors.git
cd Rock-Paper-Scissors/ui-version
# open index.html in your browser
```

---

Built by [Faiza Umatiya](https://github.com/Faizaumatiya) as part of
[The Odin Project](https://www.theodinproject.com/) Foundations course.
