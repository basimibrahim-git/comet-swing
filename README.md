# Comet Swing

A one-button arcade game. Grab planets, swing around them, fling yourself upward and outrun the void.

**Play:** https://basimibrahim-git.github.io/comet-swing/

Plain HTML canvas and JavaScript in a single `index.html` file. No dependencies, no build step, no assets.

## How to play

- **Hold** (mouse, touch or Space) to tether the comet to the nearest planet and swing around it.
- **Release** to fling off in the direction you are travelling.
- Climb as high as you can. The pink void rises from below and speeds up over time.
- The longer you stay on a tether, the faster you go.
- Collect stars. Each star within 4 seconds of the last one raises the combo, worth 25 points times the combo.
- Hitting a planet or falling into the void ends the run.

Side walls bounce the comet back. A dashed ring shows which planet the next grab will catch.

## Scoring

Score is the greatest height reached (10 units per point) plus star bonuses. The best score is saved in the browser's local storage.

## Run locally

Download `index.html` and open it in any modern browser. Sound starts after the first click or key press.

## Controls

| Input | Action |
| --- | --- |
| Mouse button, touch, or Space (hold) | Tether to nearest planet |
| Release | Fling |

## License

[MIT](LICENSE)
