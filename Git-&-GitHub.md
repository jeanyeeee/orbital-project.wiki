# Planning & Version Control
How to use GitHub and Git for Orbital (for this workshop)
#### What is the difference?
* Git: Version control
* GitHub: Uses git to host repository

## Git: Version Control
"Branches" -> work on another version of your files, and then merge later to the master branch
"Staging Area" -> changes to include in a single commit
## Set Up
Initalising a repository
* `mkdir orbital-git-demo` 
* `cd orbital-git-demo`
* `git init`

![image](https://user-images.githubusercontent.com/87226663/168411784-c15af657-67af-4fa3-8a2a-939c0b78632a.png)<b>
**Working Directory:** this is where you make changes
**Staging Area: **  Once you are ready to commit, you have to commit to the staging area. (INTERMEDIATE)
**Repository: ** If you have sufficient changes, you can commit to the repository. (FINAL)

## Commit a set of changes
* `git add <filename>`
* `git commit -m "Short message"` : commit the changes with a short message
* `git status` : check the status of the file
* If the commit is done correctly, should be "clean", if not "dirty".

### See changes
* `git log`: view all previous changes
* `git show `: shows the last commit by default

### What are the commands? 
`git log -help` : using the -help will give you more details on what the flags do

##Ignore Files (.gitignore)
Changes are committed line-by-line, for statics like images, word, we do not need these files to be version controlled.
Files like API, secret, should be ignored since there are no changes.
* .gitignore <filename>
In the file, add in the file name.
* `git add .gitignore`
* `git commit -m "Git Ignore File"`


## Separate work into different own branch
![image](https://user-images.githubusercontent.com/87226663/168412101-7199ba88-e596-48db-8fda-66b4021368ce.png)
* "master" -> this is the master branch
* `git checkout -b new-branch-name` : creates and checks out to a new branch
* `git checkout branch-name` : changing branches
## Push and pull changes to/from a common repository
