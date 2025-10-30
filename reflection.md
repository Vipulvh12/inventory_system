1. Which issues were the easiest to fix, and which were the hardest? Why? 

Easiest: The easiest fixes were the F401: 'logging' imported but unused from Flake8 and the B307: use_of_eval from Bandit. These were simple one-line deletions because the code was either unnecessary or insecure.

Hardest: The W0102: dangerous-default-value (logs=[]) from Pylint was the hardest. It wasn't hard to fix (changing to logs=None), but it was the hardest to understand. It required knowing that default mutable arguments are shared across all function calls, which is a non-obvious Python behavior that creates side effects.

2. Did the static analysis tools report any false positives? If so, describe one example. 

In this specific lab, the tools did not report any significant false positives. All the high and medium-severity issues, like the bare except, mutable default argument, and eval use, were valid and pointed to real flaws in the code. Pylint's warnings about global variables (W0603: global-statement) are valid, but using global was a deliberate (though often poor) design choice for this simple script, so one might consider it a "low-priority" warning, even if not a "false" one.

3. How would you integrate static analysis tools into your actual software development workflow? 

I would integrate them in two key places:

Local Development (Pre-commit): I would use a "pre-commit hook" (using the pre-commit framework). This would automatically run a lightweight tool like Flake8 every time I try to git commit. This ensures that no style or simple syntax errors ever make it into the repository.


Continuous Integration (CI/CD Pipeline): I would add a step in the GitHub Actions (or Jenkins/GitLab) pipeline to run all three tools (Pylint, Bandit, and Flake8). If any tool reports a high-severity error (like a new eval or a major bug), the build would fail, preventing the bad code from being merged or deployed.

4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes? 

The improvements were significant:

Robustness: The code is much less likely to crash. By replacing the bare except: with except KeyError:, the program won't accidentally hide TypeError or other critical bugs. Using .get() in getQty also prevents crashes for non-existent items.

Security: Removing eval() (flagged by Bandit) eliminated a major security vulnerability.

Correctness: Fixing the logs=[] mutable default argument (flagged by Pylint) fixed a subtle bug where logs from different addItem calls would incorrectly mix.

Readability/Maintainability: Using with open() (flagged by Pylint) and removing unused imports (flagged by Flake8) makes the code cleaner, easier to read, and more professional.