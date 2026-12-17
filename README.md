# Mirpur Mayhem

Six balls. Twelve runs. One wicket. No pressure.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Nashidamio/Last-over-cricket-simulator/blob/main/mirpur_mayhem.ipynb) · [Preview the notebook](mirpur_mayhem.ipynb)

You need four off the last ball. You pick four. So does the bowler. Who wins?

In this hand cricket game, matching numbers cost the wicket before any runs count. Choose a different number from the computer and your shot adds to the score.

## Play

1. Open the notebook in Google Colab or Jupyter with Python 3.9 or later. The game uses only the standard library.
2. Run all cells to replay a fixed match and check the scoring rules.
3. Set `PLAY_LIVE = True` in the last code cell and rerun it.
4. Enter a number from 1 to 6 for each ball, or enter `q` to quit.

Completed games write a ball-by-ball scorecard to `mirpur_live.txt` in the working directory. The next completed match replaces it.

## Sample chase

| Ball | Batter | Bowler | Runs needed | Balls left |
|---:|---:|---:|---:|---:|
| 1 | 4 | 2 | 8 | 5 |
| 2 | 2 | 5 | 6 | 4 |
| 3 | 1 | 3 | 5 | 3 |
| 4 | 6 | 4 | 0 | 2 |

The last shot takes the total to 13. The scoreboard shows zero runs needed, with two balls to spare.

## Design and tests

The replay and live game share the same scoring logic. `decide()` checks for dismissal, victory and the end of the over in that order. `update()` calculates the remaining target and balls. The notebook checks both functions, the replay result and the saved scorecard.

The bowler currently chooses each number with equal probability. That makes every shot equally risky, so six is always a strong choice. A bowler that learns from repeated shots would give the batter a reason to vary the strategy.
