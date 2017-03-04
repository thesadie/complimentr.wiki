# Welcome to the complimentr repo wiki! (you look great by the way 👍 )

This is a repo made for people to practice using Github with RStudio

## Github
* Create a directory named ‘Github’ someplace handy on your computer, this will be the directory you will save your clone of this silly R function
* Sign in to github
* go to https://github.com/thesadie/complimentr, click _Fork_ button (upper right) to create your own branch of the repo
* Go to your profile, click on the _Repositories_ tab and you should now see a _complimentr_ repository, click on it
* there is a _Clone or download_ green button, click on it and copy url 

      example : _‘https://github.com/YOUR_USER_NAME/complimentr.git’_

## RStudio 
* Create a new project 
* Click _File -> New Project -> Version Control -> Git_

1. Paste your clone url into _Repository URL:_
2. fill out project name in _Project directory name:_
3. navigate to the Github directory you made for the _Create project as subdirectory of:_
4. Click _Create Project_ button

There will now be a Git tab in your panes, you can use this pane to interact with github.

You can also open a shell at your working directory by going through the menus _Tools > Shell_, this is convenient for none GUI interactions with git you will have to do sometimes.

## Now what?
1. Change some code and save 
2. Look at the git pane, you should see the file you changed 
3. Diff or Commit, leave a message
4. Push changes back to your github repo
5. Pull request so that your changes can go join your friends' changes

## Branching Workflow
Your `master` branch _should_ be the stable, deployable version of the code. You create branches off `master` to develop all your great ideas. Here is a simplified workflow with the commands to enter in your shell:

Create a new branch and enter it in one step `git checkout -b [my-bright-idea]`  

If you want to use the push pull buttons in the git pane of R Studio `git push --set-upstream origin [my-bright-idea]`

Write code, commit often, test for bugs... Once you are happy with the changes you will want to push these edits to your remote repo `git push origin [my-bright-idea]`. I pull changes from `origin` first if I know my branch is not in sync `git pull origin [my-bright-idea]`  

Merge changes with your master branch  

    git checkout master  

    git pull origin master  
   
    git merge [my-bright-idea]

Now that your branch has been merged with master, delete it `git branch -d [my-bright-idea]`

## HELP
**what are any of these words?**
* glossary https://help.github.com/articles/github-glossary/
* git shell commands https://git-scm.com/docs

**i don't want to keep typing in my password**
* http://r-pkgs.had.co.nz/git.html#git-init

**how do i get changes from the original repo i forked?** 
* https://help.github.com/articles/configuring-a-remote-for-a-fork/
* https://help.github.com/articles/syncing-a-fork/

**whoops, i broke it**
* https://github.com/blog/2019-how-to-undo-almost-anything-with-git

**merge conflict**
* https://help.github.com/articles/about-merge-conflicts/

**anything else**
* good luck 😹😹😹😹😹😹😹😹 

