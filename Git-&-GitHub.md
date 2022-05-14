# Planning & Version Control
How to use GitHub and Git for Orbital (for this workshop)
#### What is the difference?
* Git: Version control
* GitHub: Uses git to host repository

# Git: Version Control
"Branches" -> work on another version of your files, and then merge later to the master branch
"Staging Area" -> changes to include in a single commit

# [GitHub Repositories: What are those?](https://nus-cs2103-ay2122s2.github.io/website/se-book-adapted/chapters/revisionControl.html#remote-repositories)
GitHub hoses the version of the repository hosted on the internet. You have a copy of this repository in your local.
![image](https://user-images.githubusercontent.com/87226663/168412782-ed46f078-8129-4945-8386-30531a70e761.png)

## Adding Repository to Local
`git remote add origin https://github.com/jeanyeeee/orbital-project.gite` : connecting git and github
`git branch -M main` : change the name of the branch
`git push -u origin main` 

## Pulling into Repository
To see, `git fetch`
From the remote repository -> local repo, using: `git pull`

## Pushing into repository
From the local repo to the remote repository, using `cat <file-name>`


## Adding Tagging: tag release points
Will add a tag to the change e.g. v1.0
* Add tag
* Push tag: git push

## Projects
Will display your to-dos and pull requests to your project

## Cloning 
Creating a copy of the remote repository in your local, `git clone <cloning URL>`

## Fork
Similar to using someone else's template, you can fork to your own repo. (Only on GitHub)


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
`git reset <change number: long list>`: undo the change

## Ignore Files (.gitignore)
Changes are committed line-by-line, for statics like images, word, we do not need these files to be version controlled.
Files like API, secret, should be ignored since there are no changes.
* .gitignore <filename>
In the file, add in the file name.
* `git add .gitignore`
* `git commit -m "Git Ignore File"`

## Separate work into different own branch
### Create Branches
![image](https://user-images.githubusercontent.com/87226663/168412101-7199ba88-e596-48db-8fda-66b4021368ce.png)
* "master" -> this is the master branch
* `git checkout -b new-branch-name` : creates and checks out to a new branch
* `git checkout branch-name` : changing branches
* `git checkout branch-to-merge` , `git merge branch-to-merge`: add to the main
### Delete Branches (Pruning)
* `git branch -d branch-name` : do not have to rush into deleting branches, only delete if you really do not need 

### What if there is a conflict when merging?
![image](https://user-images.githubusercontent.com/87226663/168412472-f9a5782c-773a-42c6-b549-bc01bf1c3482.png)
* `git log -graph -all`: shows the conflict between the branches
![image](https://user-images.githubusercontent.com/87226663/168412531-b92ddda0-1062-42a0-86c8-f661525f408f.png)
You have to resolve it manually, by going into the file. 
<br>
You have done it successfully if, <br>
![image](https://user-images.githubusercontent.com/87226663/168412566-948b806a-f61d-46bc-836b-16ea040928a3.png)
**Add -> Commit -> Checkout**


## Push and pull changes to/from a common repository
### Pull Requests
Similar to reviewing other people's work, we can ask our partners to make requests to change our code