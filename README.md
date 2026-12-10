# AI/ML 3M Practical Task – Starter Template

This is a Day-3-style starter package for completing an assigned AI/ML practical.
The task description was not included in the instructions shared, so this ZIP provides
the project structure, run/test workflow, and Git submission guide. Replace the TODO
section in `src/main.py` with the exact task implementation from your mentor.

## Project structure

```text
aiml-3m-practical-task-template/
├── data/                       # Input datasets (do not commit private data)
├── output/                     # Generated results
├── src/
│   └── main.py                 # Main implementation (replace TODO)
├── tests/
│   └── test_main.py            # Automated tests
├── main.py                     # Convenient project entry point
├── requirements.txt
├── README.md
├── GITHUB_PUSH_INSTRUCTIONS.md
└── .gitignore
```

## Approved stack note

Your AI/ML 3M learning stack includes CrewAI, LangGraph, MLflow, Ragas, and MLOps.
Use only the tools required by the specific Day 3 assignment and your mentor's
approved instructions. This generic template intentionally does not add those
frameworks as dependencies because the exact task is not specified.

## Setup on Windows (Git Bash)

1. Extract the ZIP.
2. Open the extracted folder in VS Code.
3. Open Terminal → Git Bash.
4. Create a virtual environment:

   ```bash
   python -m venv venv
   ```

5. Activate it:

   ```bash
   source venv/Scripts/activate
   ```

6. Install dependencies:

   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

## Run

From the project root:

```bash
python main.py
```

## Run tests

```bash
python -m pytest -v
```

## Before submission

- Implement the exact assigned task in `src/main.py`.
- Add or update tests in `tests/`.
- Add required datasets to `data/` only when permitted.
- Save generated files in `output/`.
- Update this README with the task objective, approach, and actual results.
- Run the project and tests successfully.
- Follow your mentor's branch, commit, review, and PR requirements.
