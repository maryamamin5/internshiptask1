# task1

## Purpose
A simple Python project to learn virtual environments, Git, and GitHub.
## Virtual Environment Setup
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py

## Git Commands Used
git init                        # Initialize repo
git add .                       # Stage files
git commit -m "message"         # Commit
git checkout -b branch-name     # Create branch
git merge branch-name           # Merge branch
git rebase main                 # Rebase
git push origin main            # Push to GitHub

## Merge Conflict
Two branches changed the same line differently.
Git could not auto-merge so it showed conflict markers.
I manually picked the correct line and committed the fix.

**Merge** = combines branches, keeps full history
**Rebase** = moves your commits on top of main, cleaner history

## Lessons Learned
- venv keep packages separate per project
- always commit before switching branches
- rebase makes history cleaner but merge is safer for teamwork