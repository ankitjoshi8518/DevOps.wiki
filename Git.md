![image](https://user-images.githubusercontent.com/51059319/156877078-c7957031-7e7c-4f39-a515-cb456afb6db9.png)

yum install git
git version
git status - gives details about all files in directory


1) initialize git repo- git init - go to directory and initialize the directory as git repository. This creates .git directory in the folder
to track changes
2) choose what files to track - git add file1 file2 file3 OR git add . for entire directory. By default no files are tracked
3) Make the changes to the required files
4) use git add filename - to stage changes made to filename and ready to be commited
5) git commit -m "message" 

Working with Remote repository

git remote add  reponame "URL"          # adding new remote repository. Name of the  repo is just for reference on local computer
git push reponame <branch>
git push origin master

git repository can also be cloned from a location to another.
git clone /currentlocationofgitrepo /newlocation

git clone https://URL
git remote -v  # list of all remote repositories. If github project is cloned, remote repository is setup automatically with name Origin (original)
git pull  # pull latest changes from the repository




