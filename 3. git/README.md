# Git & Workflow – Training Plan

# היי, בכל פעם שאתם מגיעים כאן למושג חדש או פקודה, צרפו לי הסבר על המושג הזה וצילומי מסך של פקודות שביצעתם ומה הייתה התוצאה. כך אוכל לבחון אתכם לאחר מכן.


## Intro

### Deliveries:
- What is git
- Why do you need version control code (why can't I just write code and store it on my computer?)

### Reading materials:
- Git in 100 seconds video
- https://stackoverflow.com/questions/1408450/why-should-i-use-version-control

### Timing:
- DIY: 1.5h
- Frontal

------------------------------------------------------------

## Basic terminology
### Deliveries:
- Repository
  - Working directory
  - Staging area
  - Local repo
  - Remote repo
- Branch

### Reading materials:
- Learn the Basics of Git in Under 10 Minutes (until Step 0 not including)
- Git-ing started with Git

### Timing:
- DIY: 2.0h
- Frontal

### Drill:
- Create a repository and push changes from your working directory to the remote, then download this repository to another location on your computer.
  - Explain which commands you've used for each stage.
- Explain the difference between my_branch and origin/my_branch
- Explain the difference between fetch and pull

------------------------------------------------------------

## Commands
### Deliveries:
- clone
- init
- status
- add
- commit
- push
- diff
- fetch
- pull
- branch
- checkout
  - -f
  - -b
- revert
- reset
- rebase
  - -i
- merge
- cherry-pick
- stash
  - pop
  - clear
  - list
- blame
- bisect
- merge conflict (not a command)

### Reading materials:
- https://rogerdudler.github.io/git-guide/
- https://dzone.com/articles/top-20-git-commands-with-examples
- man page
- google

### Timing:
- DIY: 5.0h
- Frontal

### Drill:
- Explain the difference between using rebase and merge for combining branches and pros/cons
- Play with an interactive rebase, try out all of the different options (run rebase -i on something)
- Explain the difference between revert and reset, and between a soft reset and a hard reset
- GitLab Git Workshop (this will also teach you merge conflicts)

------------------------------------------------------------

## Special Files
### Deliveries:
- .gitignore
- README.md
- Changelog
- Know that it exists:
  - .gitattributes
  - .gitmodules

### Reading materials:
- google

### Timing:
- DIY: 0.5h

------------------------------------------------------------

## Branching
### Deliveries:
- Why do we need branching?
- Commit hash
- HEAD
  - Relative ref
    - ^
    - ~
- Tags
  - Why do we tag?

### Reading materials:
- https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows
- google

### Timing:
- DIY: 3.0h
- Frontal

### Drill:
- Open Learn Git Branching and do all the levels up to "moving work around" at the "main" part, and then do the first segment of the "remote" part.

------------------------------------------------------------

## Workflow
### Deliveries:
- Tag
  - Semantic versioning
    - Pre-release
    - Build metadata
    - Range
  - lightweight vs annotated
- Merge request / pull request
- Workflows
  - Feature branches
  - Release branches
  - Environment branches
- Release
- Issues
- Milestone

### Reading materials:
- https://semver.org
- https://stackoverflow.com/questions/11514075/what-is-the-difference-between-an-annotated-and-unannotated-tag
- GitFlow
- GitLab Flow article
- google

### Timing:
- DIY: 3.5h
- Frontal
