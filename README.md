# PS11 — Fire spread simulation

Fix the `spread_fire` function so the fire can also reach the cells on the right and bottom edges of the forest.

**Due:** 06/01/2027 at 08:45 (Asia/Jerusalem).

<a href="https://colab.research.google.com/github/TelHai-python-Odyssey-CS-2027/ps11/blob/main/ps11.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a> **Open the notebook in Colab** (Ctrl+click / ⌘+click)

Hebrew walkthrough (optional): `ps11_hebrew_instructions.pdf`.

## Instructions

Follow the steps in `ps11.ipynb`. Modify **only** the `spread_fire` function in `spread_fire.py`:

- A tree (`1`) catches fire (`2`) if one of its four neighbors (up, down, left, right) is burning.
- Every cell must be updated, including the edges of the grid.
- Do not let neighbors "wrap around" the grid (index `-1` is the last row/column in Python).

The last cell of `ps11.ipynb` is a self-check: run it after updating `spread_fire`, and fix your function until all four cases pass. The autograder uses the same rules.

## How to submit

1. Accept the Classroom assignment (creates your private GitHub repo).
2. Update `spread_fire.py` and commit it to your repo.
3. Create a **Release** on GitHub when you are done (same submission style as previous graded problem sets).

## Autograder

The autograder runs your `spread_fire` on a hidden 30×30 forest until the fire stops spreading and compares the final grid to the expected one.
