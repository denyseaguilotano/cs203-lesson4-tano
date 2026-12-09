# CS 203 Lesson 4 Activity

Name: Denyse A. Tano

## Step 2: Debugger

- **Values of total and n at each pause:**
  - Pause 1: total = 0, n = 4
  - Pause 2: total = 4, n = 8
  - Pause 3: total = 12, n = 15
- **Final printed result:** 27

## Step 3: Linter

- **Rule codes and messages Ruff showed:** F841 – Local variable `unused` is assigned to but never used.
- **What --fix fixed, and what I fixed myself:** Ruff did not automatically fix F841 because it required an unsafe fix. I manually removed the unused variable.
- **What ruff format changed:** It fixed spacing around operators, function calls, and blank lines to improve code readability.

## Step 4: Packages

- **What is in package.json:** Project information, scripts, and dependencies, including Lodash.
- **What is in package-lock.json:** The exact installed package versions and other installation details.
- **Why node_modules has so many folders:** It contains installed packages and their dependencies.

## Questions for class
- None.