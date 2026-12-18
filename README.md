# ABROSITY | Study Abroad Management System

Group 5 software engineering lab. This repository simulates software delivery through text changes. Students compare programs, applicants track documents and deadlines, consultants advise authorized applicants, and administrators maintain the catalog.

## Start a task

1. Clone this repository and run `git fetch origin`. Configure your own Git identity locally.
2. Pick an unassigned Trello card, claim it and move it to In Progress. Match its title to the story index in the development branch. AB numbers are project references. Record the actual board number separately.
3. Run `git switch dev`, then `git pull --ff-only origin dev`. Create a branch using `git switch -c feature/T-14` (replace T-14 with your assigned card ID).
4. Copy the matching story into a text file under tasks, add the card serial and describe the simulated change. Add a section to PROJECT_FEATURES.md with the expected outcome. Never commit student records, credentials or board invitation links.
5. Stage only your files, commit with the card ID and a descriptive message, then run `git push -u origin HEAD`.
6. Open a pull request into dev. Have another member compare the change with the card and record the result. Resolve conflicts on your branch and request review again.

## Release

Promote reviewed work from dev to stage for acceptance checks and then to main. Record release changes in CHANGELOG.md. Save the review links, final Trello screenshot and output of `git log --graph --oneline --all --decorate` for assessment.
