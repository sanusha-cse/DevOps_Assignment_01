\# Version Control Using Git



\## Scenario



A team of five developers is working on the same project. One developer accidentally overwrites another developer's code. Git branching, merging, and version control can prevent this problem by allowing developers to work independently and combine their changes safely.



\## 1. Git Branching



\- Each developer creates a separate branch for their assigned task.

\- Developers can modify their code without affecting the main project.

\- For example, Developer 1 works on the login feature, while Developer 2 works on the registration feature.

\- This prevents developers from accidentally overwriting each other's code.



\## 2. Git Merging



\- After completing their work, developers create a Pull Request.

\- The team leader reviews the changes before merging them into the main branch.

\- Git combines the changes from different branches.

\- If two developers modify the same lines, Git identifies a merge conflict.

\- Developers resolve the conflict before completing the merge.



\## 3. Version Control



\- Git maintains a history of all code changes.

\- Every commit records what was changed and who made the changes.

\- If a developer accidentally overwrites another developer's code, the team can identify the previous version and restore it.

\- Commands such as `git log`, `git diff`, and `git revert` help track and recover changes.



\## 4. Git Workflow



1\. Create a separate branch for each developer.

2\. Make code changes in the respective branch.

3\. Save changes using `git add` and `git commit`.

4\. Push the branch to GitHub.

5\. Create a Pull Request.

6\. Review the code and resolve conflicts if necessary.

7\. Merge the approved changes into the main branch.



\## 5. Advantages



\- Prevents accidental code overwriting.

\- Supports teamwork and collaboration.

\- Maintains a complete history of changes.

\- Helps identify and resolve merge conflicts.

\- Allows recovery of previous code versions.

\- Improves project management and code quality.



\## Conclusion



Git branching, merging, and version control help five developers work on the same project safely and independently. Branches prevent direct interference, merging combines approved changes, and version history helps recover lost code. Therefore, Git ensures better collaboration and protects the project from accidental code overwriting.

