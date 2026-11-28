\# Assignment 1 – Scenario-Based Answers



\### 1. What happens when a file is untracked? How can you commit it?



An untracked file is a newly created file that Git is not tracking yet.

To include it in a commit, use:



git add filename

git commit -m "Add new file"



\### 2. What is the difference between git diff and git diff --staged?



\- git diff displays changes that have not been staged.

\- git diff --staged displays changes that have been staged but not yet committed.



\### 3. What happens if manager.env is already tracked and then added to .gitignore?



Git continues tracking files that were already committed. Adding them to .gitignore does not stop tracking them.



To stop tracking the file while keeping it locally, use:



git rm --cached manager.env



Then commit the change.



\### 4. What is the difference between git restore and git restore --staged?



\- git restore filename discards unstaged changes and restores the last committed version.

\- git restore --staged filename removes a file from the staging area but keeps its working-directory changes.



\### 5. Why is rewriting a commit message useful?



A clear commit message explains the purpose of a change and makes project history easier to understand. Correcting an unclear message improves readability and maintainability.



Note: Rewriting a commit changes history. Follow the instructor's direction because the assignment also includes a rule against rewriting commit history.

