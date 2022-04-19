git config user.name and user.email 
git log = displays logs of commits
git log --name-only = along with date, time, hash and username this also displays the files that have been changed
git log --oneline = displays git logs in oneline instead of multiple
git log -n 1 = displays latest 1 commit from entire logs

BRANCH

branch is a pointer to specific commit
git checkout -b sarah = create new branch names sarah and switch to it
git commit -am "message" = add all files and commit with a message
 git log --graph --decorate to see previous commit history along with the branch they were committed on.
![image](https://user-images.githubusercontent.com/51059319/163690185-dd9e0cb0-c8dc-4566-82e5-61954e3bce13.png)

git rebase = used to combine multiple commits into one
git cherry-pick 0aauaas = pick the specific commit ID and apply it on top of the current branch
git revery 0aasdii = pick the specific commit ID and reverts it and keeps the history

![image](https://user-images.githubusercontent.com/51059319/163854655-cd54af55-2b31-4787-ad40-153b103f9f20.png)

![image](https://user-images.githubusercontent.com/51059319/163854875-e2deba6b-68ac-4833-b021-4f546ae07a72.png)

![image](https://user-images.githubusercontent.com/51059319/163854890-b980ce22-37e8-4cb6-a6b0-e9f238f6a0ea.png)

Say for example we are working on a file and another user wants us to quickly fix something in another branch.
Instead of committing changes, we can use Git stash. It will keep the move file from staging area to stash and once we are done
fixing other problem, we can use git stash pop command to bring the file back to the staging area

![image](https://user-images.githubusercontent.com/51059319/163855148-92051c01-1e09-4dea-be0f-843bf84f7253.png)

![image](https://user-images.githubusercontent.com/51059319/163855172-0aa855ce-bb87-4393-81e4-0bfdf3a86b7b.png)

git reflog

![image](https://user-images.githubusercontent.com/51059319/163912100-eb831dde-026e-4dd1-a144-a04697f5268a.png)

![image](https://user-images.githubusercontent.com/51059319/163912142-8f0fe6df-6322-4aff-a6cd-ac58c9995567.png)

![image](https://user-images.githubusercontent.com/51059319/163912158-1940162e-9a40-430f-a974-09f995ef8d5d.png)

![image](https://user-images.githubusercontent.com/51059319/163912276-63ad0dbf-86d3-41f8-af06-cdcfb6987e63.png)

![image](https://user-images.githubusercontent.com/51059319/163912455-2ea7076a-5c22-41d6-a5cd-6715ce6088df.png)

![image](https://user-images.githubusercontent.com/51059319/163912710-56515502-3a84-480e-a1ef-6104e6238a19.png)


commit points to a folder and blob file which makes it easy for restore and control version
