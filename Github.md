# [GitHub Repositories: What are those?](https://nus-cs2103-ay2122s2.github.io/website/se-book-adapted/chapters/revisionControl.html#remote-repositories)
GitHub hoses the version of the repository hosted on the internet. You have a copy of this repository in your local.
![image](https://user-images.githubusercontent.com/87226663/168412782-ed46f078-8129-4945-8386-30531a70e761.png)

### Adding Repository to Local
`git remote add origin https://github.com/jeanyeeee/orbital-project.gite` : connecting git and github
`git branch -M main` : change the name of the branch
`git push -u origin main` 

### Pulling into Repository
To see, `git fetch`
From the remote repository -> local repo, using: `git pull`

### Pushing into repository
From the local repo to the remote repository, using `cat <file-name>`


### Adding Tagging: tag release points
Will add a tag to the change e.g. v1.0
* Add tag
* Push tag: git push

### Projects
Will display your to-dos and pull requests to your project

### Cloning 
Creating a copy of the remote repository in your local, `git clone <cloning URL>`

### Fork
Similar to using someone else's template, you can fork to your own repo. (Only on GitHub)

### Push and pull changes to/from a common repository
#### Pull Requests
Similar to reviewing other people's work, we can ask our partners to make requests to change our code