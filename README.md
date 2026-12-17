# Crossword — CSP Puzzle Generator

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![CS50 AI](https://img.shields.io/badge/CS50AI-Project%203a-A51C30)
![Tests](https://img.shields.io/badge/Tests-check50-blue)

An AI that generates crossword puzzles by modeling the task as a **constraint satisfaction problem** and solving it with arc consistency (AC3) plus backtracking search. Built for **CS50's Introduction to Artificial Intelligence with Python**.

## How It Works
Each blank sequence is a variable (start, direction, length) with a domain of candidate words.
- **Node consistency:** keep only words matching the variable's length.
- **Arc consistency (AC3):** prune words that conflict with overlapping neighbors.
- **Backtracking search:** assign words using MRV + degree heuristics and the least-constraining-values heuristic, interleaved with MAC inference.
- **Constraints:** all words distinct; overlapping squares share the same letter.

## Key Functions
`enforce_node_consistency`, `revise`, `ac3`, `assignment_complete`, `consistent`, `order_domain_values`, `select_unassigned_variable`, `backtrack`.

## Project Structure
```text
crossword/
├── generate.py        # CSP solver (my implementation)
├── crossword.py       # Provided puzzle model
├── data/              # Structure + words files
├── requirements.txt   # Pillow (for image output)
├── .gitignore
└── README.md
```

## Run
```powershell
pip install -r requirements.txt
python generate.py data/structure1.txt data/words1.txt output.png
```

## Author
**Nabeel Mirza** — [@nabeelmirza1105-a11y](https://github.com/nabeelmirza1105-a11y)

## References
[CS50 AI — Crossword](https://cs50.harvard.edu/ai/projects/3/crossword/)