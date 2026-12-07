# Course Grade Tracker

DBTE7556 | Introduction to Python Programming | Symbiosis International University Dubai
Name: Mohammed Hizan

A small Python app for students. You enter each quiz, assignment or exam with its score and weight (% of the course). The app shows your current grade, the letter grade and the score you still need on the remaining work to reach your target. Records are saved to a JSON file and can be reopened later.

## Files

| File | What it is |
|---|---|
| `Hizan_Phase2_grade_tracker.ipynb` | Phase 2: the GradeTracker class, console version and tests |
| `Hizan_Phase3_gradio_app.ipynb` | Phase 3: the Gradio app with save and load |
| `grades.json` | Sample saved record (Hizan - Python) |
| `requirements.txt` | Required package |
| `Hizan_Final_Report.docx` | Final report |

## Required packages

- Python 3
- `gradio` (listed in `requirements.txt`)

The other modules (`json`, `math`, `os`) come with Python.

## How to launch the app

1. Open `Hizan_Phase3_gradio_app.ipynb` in Google Colab or Jupyter Notebook.
2. Run all the cells. The second cell installs gradio if it is missing (`%pip install -q gradio`).
3. The app screen appears below the last cell.
4. Type the student name, course and target grade. Then type an assessment name, maximum score, your score and weight, and press **Add assessment**. Repeat for each assessment.
5. Press **Save record**. The file `grades.json` is created in the same folder as the notebook.

## How to open a saved record

1. Restart the notebook and run all the cells again.
2. Type the same student name and course.
3. Press **Load record**. The saved assessments and the summary come back.

To try it with the sample file, put `grades.json` in the same folder as the notebook, type `Hizan` and `Python`, and press **Load record**.

In Google Colab the file is kept in temporary storage, so download `grades.json` from the Files panel before closing the session.

## Tests

Open `Hizan_Phase2_grade_tracker.ipynb`, run all the cells, then run `run_tests()`. It prints expected and actual results for each test (16 of 16 pass).
