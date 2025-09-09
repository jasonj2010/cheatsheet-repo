Linux & Git Cheat Sheet

This repo is a quick reference for useful Linux and Git commands.
## Linux Commands
1. ### ls — List files in a directory
- Basic: `ls`
- Long list: `ls -l`
- Hidden: `ls -la`
- Human sizes: `ls -lh`
2. ### cd — Change directory
- Into folder: `cd projects`
- Up one: `cd ..`
- Home: `cd ~`
- Previous: `cd -`
3. ### pwd — Print working directory
- Absolute path of current directory: `pwd`
4. ### mkdir — Make a new directory
- Single dir: `mkdir notes`
- Nested parents: `mkdir -p a/b/c`
5. ### rm — Remove files
- Remove file: `rm file.txt`
- Recursive dir: `rm -r old_dir`
- Force + recursive (danger!): `rm -rf build/`
6. ### cp — Copy files/directories
- Copy file: `cp a.txt b.txt`
- Copy dir recursively: `cp -r src/ backup/`
- Preserve attrs: `cp -a src/ backup/`
7. ### mv — Move/rename files
- Rename: `mv old.txt new.txt`
- Move to folder: `mv notes.txt docs/`
8. ### more — Display file contents (paged)
- Page through: `more README.md`
- Tip: `less` often preferred: `less README.md`
9. ### cat — View/concatenate files
- Show file: `cat file.txt`
- Number lines: `cat -n file.txt`
- Concatenate: `cat a.txt b.txt > all.txt`
10. ### grep — Search text inside files
- Basic: `grep "main" *.c`
- Recursive: `grep -R "TODO" .`
- Ignore case: `grep -i "error" logfile`
- With line numbers: `grep -n "init" app.log`
11. ### chmod — Change file permissions
- Add execute (user): `chmod u+x script.sh`
- Numeric mode: `chmod 644 file.txt` (rw-r--r--)
- Recursive on dir: `chmod -R 755 public/`
12. ### groups — List groups you belong to
- Your groups: `groups`
- Another user: `groups username`
13. ### rmdir — Remove empty directories
- Remove empty dir: `rmdir empty_dir`
- Remove parents if empty: `rmdir -p a/b/c`
14. ### * — Wildcard (globbing)
- Match any characters: `ls *.log`
- With grep: `grep ERROR *.log`
- Note: shell expands wildcard before the command runs
15. ### u — Permission class: user (owner)
- Add execute for user: `chmod u+x script.sh`
- Remove write for user: `chmod u-w file.txt`
16. ### g — Permission class: group
- Add read for group: `chmod g+r notes.txt`
- Remove execute for group: `chmod g-x deploy.sh`
17. ### o — Permission class: others (world)
- Remove read for others: `chmod o-r secret.txt`
- Add execute for others (rare): `chmod o+x tool.sh`
18. ### r — Permission: read
- Give read to user: `chmod u+r file.txt`
- Numeric includes read: `chmod 644 file.txt` (6 = rw-)
19. ### w — Permission: write
- Remove write from group: `chmod g-w file.txt`
- Numeric includes write: `chmod 664 file.txt` (6 = rw-)
20. ### x — Permission: execute
- Make script executable: `chmod +x script.sh`
- Directories need x to enter: `chmod u+x mydir`
## Git Commands
21. ### git init — Initialize a repository
- Start a repo in current dir: `git init`
- Or with default branch name: `git init -b main`
22. ### git status — Show working tree state
- What changed / staged: `git status`
- Short form: `git status -s`
23. ### git add — Stage changes
- Stage a file: `git add readme.md`
- Stage all tracked/modified: `git add -u`
- Stage everything (new & modified): `git add .`
24. ### git commit — Save changes with a message
- Commit staged: `git commit -m "Add ls examples"`
- Amend last commit message: `git commit --amend`
25. ### git push — Upload commits to remote
- First push + set upstream: `git push -u origin main`
- Regular push: `git push`


