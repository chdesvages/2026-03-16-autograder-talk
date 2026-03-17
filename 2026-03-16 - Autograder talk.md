---
type: note
title: The joys and headaches of autograding with unit tests (Python + Gradescope edition)
author: Charlotte Desvages, School of Mathematics and Maxwell Institute for the Mathematical Sciences, University of Edinburgh
date: 2026-03-16
---

---

## What do I teach?

- Introductory programming with Python for mathematics students.
- **Computing and Numerics**: Y2 compulsory course, focus on mathematical computing.
- **Python Programming**: MSc course, focus on programming skills and working with data.
- 200+ students on each course.

---

## Assessment format

- Project assignments to complete over 3 weeks.
- Instructions in a **Jupyter notebook**, students write their code as **functions in `.py` modules**.
- Students submit their modules to Gradescope.
- Examples: ranked choice voting, basic image processing

---

## Why autograding?

- Makes marking easier, faster, and more reliable; scales much better for large courses.
- Allows to set up some tests visible to students, e.g. to ensure that they've submitted the correct files, or to give some early feedback.
- Autograding doesn't have to mean no human intervention -- it's still very useful in a manual marking workflow!

_Caveat:_ writing useful tests is _hard_ and can take a long time for the course organiser.

---

## Minimal setup for Python

- A **programming assignment** set up in **Gradescope**.
- A folder with a specific structure, containing configuration files and `unittest` tests (I made myself [a template](https://github.com/chdesvages/gradescope-autograder-template) to set up the folder easily), to be zipped and uploaded to your Gradescope assignment.
- The [`gradescope-utils` package](https://github.com/gradescope/gradescope-utils) to use the decorators that allow you to easily give marks, partial marks, and change the visibility for each test.

---

## Nice-to-haves

- **Autograder folder on GitHub** with deploy keys, to avoid having to re-zip and re-upload the autograder folder every time you make a change.
- Some **template files** with minimal setup for checking file names, function arguments, etc. -- tests you'd always want to have in any assignment.
- **Obfuscated model solutions** to compare student output with model solution output without risking exposing model solutions to savvy students.

---

## The marking workflow

- Students submit their code to Gradescope, which triggers the autograder.
- Marking is distributed to markers as usual, with instructions:
	- If student got full autograder marks, quick spot-check and validate.
	- If student got partial marks or no marks, look closer to make sure the penalty is fair.
	- If the penalty is not fair, make a manual adjustment.

---

## The painful bits

- **Writing useful tests**!
- Giving **partial marks** for partially correct answers.
- Making sure that tests give **useful feedback** for students (and for markers).

---

## Demo/questions?
