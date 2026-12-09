# AI-311 — Intro to Logic Project (2026–2027)

Cairo University — Faculty of Computers and Artificial Intelligence[cite: 1]

This project solves two logic puzzles using logical representation and inference algorithms in Python, based on the course reference code from `aima-python` (`aima/logic.py` and `aima/utils.py`)[cite: 1, 5, 6, 8].

---

## Project Structure

* `ID1_ID2_ID3_ID4_ID5_GroupNumber.ipynb` (or `.py`) — Implementation of the knowledge bases, inference routines, and answers to all riddle questions[cite: 1, 3, 4]
* `prop.txt` — Puzzle 1 Propositional Logic knowledge base converted to Conjunctive Normal Form (CNF), one clause per line, with facts and rules clearly separated[cite: 2, 3]
* `FOL.txt` / `fol.txt` — Puzzle 2 First-Order Logic (FOL) knowledge base with predicate definitions, constants, facts, and rules (no CNF conversion)[cite: 3, 11]
* `README.md` — Project documentation[cite: 1]

---

## Puzzles Overview

### Puzzle 1: The Cake Thief on Knights and Knaves Island (Propositional Logic)
Five inhabitants (**Omar**, **Salma**, **Youssef**, **Laila**, and **Nour**) are either Knights (always tell the truth) or Knaves (always lie). Exactly one inhabitant ate the cake, and that inhabitant is a Knave[cite: 2].

* **Questions Answered:**
  1. Who ate the cake? → **Omar**[cite: 2]
  2. Is Omar telling the truth? → **False**[cite: 2]
  3. Is Laila a Knight? → **True**[cite: 2]
  4. Who are the Knaves? → **Omar, Youssef**[cite: 2]

### Puzzle 2: The Mahmoud Cousins at the Faculty (First-Order Logic)
Models family relationships, robotics club memberships/projects, and course prerequisite/registration rules for **Ali** and **Sara** using First-Order Logic[cite: 2, 3, 11].

* **Questions Answered:**
  1. Who are the sponsors of the club? → **Hassan, Karim**[cite: 3, 11]
  2. Who knows Python? → **Sara**[cite: 3, 11]
  3. Which students can register for AI311? → **Ali**[cite: 3, 11]
  4. Is Ali eligible for academic advising? → **True**[cite: 3, 11]

---

## How to Run

1. Place your notebook/script, `prop.txt`, and `FOL.txt` in the same folder[cite: 3, 11].
2. Ensure the `aima` package (`aima/logic.py` and `aima/utils.py`) is available in your Python environment or working directory[cite: 5, 6, 8].
3. Run all cells in the notebook/script so all outputs are displayed[cite: 3].

---

## Submission Notes

* Follow the file naming format `ID1_ID2_ID3_ID4_ID5_GroupNumber.ipynb` (up to 5 members per group)[cite: 1].
* Do not use external logic libraries outside the provided reference code[cite: 3].
