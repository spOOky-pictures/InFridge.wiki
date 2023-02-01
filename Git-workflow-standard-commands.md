Description
[Edit](https://trello.com/c/HElllIMw/37-common-workflow#)
Check currently selected branch  
```git branch```

Create a branch  
```git branch <branch name>```

Specify the branch you want to work on  
```git checkout <branch name>```

Show details of staging area  
```git status```

Add files to the staging area  
```git add . or git add -A where the period represents everything in the current directory;```

Commit to Git with a description of commit purpose  
```git commit -m "<message>"```

OPTIONAL COMMANDS
Stash the current branch changes for later use and return to master branch  
```git stash -u```

Recall stashed changes to continue working on them  
```git stash pop```

Check for any changes made on the remote repository  
```git pull origin <branch name>```

Display merged branches  
```git branch --merged```

Merge a branch to currently selected branch  
```git merge <branch name>```

Push new changes to remote branch/repository  
```git push origin <branch name>```

Delete a branch locally  
```git branch -d <branch name>```

Display details of last commit  
```git log```