# Tic Tac Toe with Prover9

A Pygame Tic Tac Toe where a theorem prover decides who won. After every move the game writes the board as first-order logic facts, adds the eight winning lines as rules, and asks [Prover9](https://www.cs.unm.edu/~mccune/prover9/) to prove `win(X)` or `win(O)`. If the proof succeeds, the game ends.

<p align="center"><img src="docs/screenshots/game.png" width="400" alt="Tic Tac Toe game with the user winning"></p>

## How the logic works

`prover.py` turns the board into an input file like this:

```
formulas(assumptions).
mark(1,1,X).
mark(1,2,O).
mark(1,3,E).
...
mark(1,1,X) & mark(1,2,X) & mark(1,3,X) -> win(X).
...
end_of_list.

formulas(goals).
win(X).
end_of_list.
```

It then runs `bin/prover9 -f solve.in` and checks the output for a proof.

## Gameplay

- You play X and the computer plays O. The computer picks a random empty cell after a short delay.
- The game keeps a running score of your wins, the computer's wins and ties.
- A popup shows the result when a game ends, and the restart button starts a new round.

## Running it

Requires Python 3.10+ and Linux, because the repo ships a Linux Prover9 binary in `bin/`.

```bash
pip install -r requirements.txt
python game.py
```

On another OS, install Prover9 yourself and change the path in `prover.py`.
