GitHub Interview Test

Machine Test: GitHub Fundamentals (Interview Oriented)

	
Student Name	Ajosh Varghese
Batch Name	09:15 - 10:15
Machine Test Title	GitHub Fundamentals (Interview Oriented)
Repository	github-interview-test
Repository Link	https://github.com/ajoshvarghese94/github-interview-test


Completed Tasks
Task	Description	Commands Used
1	Create GitHub repository	Created github-interview-test on github.com
2	Local project setup	mkdir github-interview-test, cd github-interview-test, git init -b main, echo "GitHub Fundamentals Machine Test" > README.md
3	First commit	git add ., git commit -m "Initial commit"
4	Connect GitHub repository	git remote add origin <repository-url>, git remote -v
5	Push to GitHub	git push -u origin main
6	Update project	echo "Learning GitHub Workflow" >> README.md, git commit -m "Updated README", git push
7	Clone repository	git clone <repository-url> github-clone, ls
8	Pull latest changes	git pull origin main
9	Repository inspection	git status, git log --oneline, git remote -v
Task 9: Purpose of each command
git status shows the current state of the project: which branch I am on, which files are modified, staged, or untracked, and whether I am ahead or behind the remote.
git log --oneline shows the commit history in a short form, one line per commit, with the short commit ID and message.
git remote -v shows the remote repositories connected to this project and their URLs (fetch and push).
Screenshots

Task 1: GitHub repository created
![Task 1](Task1.png)


Task 2: Local project setup
![Task 2](Task2.png)


Task 3: First commit
![Task 3](Task3.png)


Task 4: git remote -v
![Task 4](Task4.png)


Task 5: Successful push
![Task 5](Task5.png)


Task 6: Update and second push (git log --oneline)
![Task 6](Task6.png)


Task 7: Successful clone
![Task 7](Task7.png)


Task 8: git pull origin main
![Task 8](Task8.png)


Task 9: Repository inspection
![Task 9](Task9.png)


Interview Question Answers
1. What is GitHub?

GitHub is a website where we store our Git repositories online. It lets us keep a backup of our code, share it, and work on it together with other people.

2. Difference between Git and GitHub?
Git is a tool that runs on our computer. It tracks changes in our files and keeps the history.
GitHub is an online service that hosts Git repositories, so teams can share and collaborate.

Git works without GitHub, but GitHub needs Git.

3. What is a Remote Repository?

A remote repository is a copy of the project stored on a server, such as GitHub, instead of on our own computer. We connect to it using a URL.

4. What does git clone do?

It downloads a complete copy of a remote repository to our computer, with all files and history. It also sets up origin automatically. Example: git clone <repository-url>

5. Difference between git push and git pull?
git push sends our local commits to the remote repository (upload).
git pull brings new changes from the remote repository into our local one (download and merge).
6. What is Forking?

Forking means making our own copy of someone else's repository in our GitHub account. We can change our copy freely without affecting the original. It is mostly used to contribute to other people's projects.

7. What is a Pull Request?

A Pull Request (PR) is a request to merge our changes into another branch or repository. The team can review the code, comment, and then approve and merge it.

8. What does git remote -v display?

It shows the names and URLs of the remote repositories linked to our project, for both fetch and push. For example: origin  https://github.com/user/repo.git (fetch).

9. Why is GitHub important in DevOps?
Stores code in one central place, with full history.
Helps teams work together using branches and pull requests.
Code review improves quality.
Works with CI/CD tools (like GitHub Actions and Jenkins), so code can be built, tested, and deployed automatically when we push.
Keeps a backup, and we can go back to an older version if something breaks.

10. Explain the standard GitHub workflow.
Clone (or fork) the repository.
Create a new branch.
Modify the files.
Add and commit the changes.
Push the branch to GitHub.
Open a Pull Request.
Team reviews and approves.
Merge into the main branch.
Pull the latest changes to the local computer.

11. What happens if two developers push changes to the same repository?

If they change different files or different parts of a file, Git can merge them. But if the second developer's local copy is behind, the push is rejected. They must run git pull first to get the other changes. If both edited the same lines, a merge conflict happens, and they must fix it manually, then commit and push again.

12. Why is Pull Request approval important?
Another person checks the code for bugs and mistakes before it reaches the main branch.
It keeps the quality of the code high.
It stops unreviewed or harmful code from going into production.
It helps the team learn and know what changed.

13. What is the purpose of the origin keyword?

origin is the default short name for the remote repository's URL. Instead of typing the long URL every time, we use origin. Example: git push origin main.

14. Difference between local and remote repository?
Local repository: stored on our own computer. We can work offline, and only we can see it.
Remote repository: stored on a server like GitHub. It is shared, and the whole team can access it.

We send changes between them using git push and git pull.

15. Purpose of git log --oneline?

It shows the commit history in a short, easy-to-read form: one line per commit, with the short commit ID and the message. It is useful to quickly see what was done.

Bonus Practical Answers

Q1. Remove a remote repository configuration

git remote remove origin

Q2. Rename master to main

git branch -m master main

Q3. Check the current branch

git branch --show-current

(git status also shows it on the first line.)

Q4. View all branches

git branch -a

-a shows both local and remote branches.

Q5. Clone a repository into a custom folder name

git clone <repository-url> my-custom-folder
Collaboration Flow

Create Repository → Clone → Modify → Commit → Push → Pull → Fork → Pull Request → Collaboration

Summary

In this test I created a GitHub repository, connected it to a local project, pushed commits, cloned the repository, and pulled changes made on GitHub. I also learned how the main Git and GitHub commands work together in the DevOps workflow.