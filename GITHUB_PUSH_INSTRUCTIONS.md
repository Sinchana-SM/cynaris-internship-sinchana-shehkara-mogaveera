# GitHub commit and push instructions

> Use the branch name required by your mentor. The previous Week 1 convention was
> `feat/aiml-W1-[your-name]`; do not reuse it blindly if the Day 3 instructions
> specify a different branch.

## 1. Check the repository and branch

```bash
git status
git branch
```

If starting from the repository's main branch (use the actual default branch name):

```bash
git checkout main
git pull origin main
git checkout -b feat/aiml-W1-sinchana
```

If the required branch already exists locally:

```bash
git checkout feat/aiml-W1-sinchana
```

## 2. Implement and test

```bash
python main.py
python -m pytest -v
```

Do not commit until the actual task is implemented and tests pass.

## 3. Make descriptive commits

The internship guidance previously shared required at least two descriptive commits.
Example split:

```bash
git add src/ tests/
git commit -m "feat: implement assigned AI ML practical task"

git add README.md requirements.txt .gitignore GITHUB_PUSH_INSTRUCTIONS.md
git commit -m "docs: add setup instructions and task documentation"
```

Adapt the files and messages to the real changes. Do not create empty or misleading commits.

## 4. Push

```bash
git push -u origin feat/aiml-W1-sinchana
```

## 5. Pull request

Open the repository on GitHub, create a Pull Request from your feature branch
into the repository's required base branch, describe the implementation and tests,
and request the required mentor/CIA reviews.
