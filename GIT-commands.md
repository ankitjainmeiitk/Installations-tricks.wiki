
1. install:

apt-get install git-core


2. username:

git config --global user.name "John Doe"


3. email:

git config --global user.email johndoe@example.com


4. editor:

git config --global core.editor vim


5. checkin config settings:

git config --list


6. initialise new directory:

git init


7. add directories

git add


8. checking status:

git status


9. ignoring files/folder (.gitignore file)

sample:

# a comment this is ignored

*.a no .a files

# but do track lib.a, even though you’re ignoring .a files above

!lib.a

# ignore all files in the build/ directory

build/

# ignore doc/notes.txt, but not doc/server/arch.txt

doc/*.txt #


10. differential change:

git diff


11. commit:

git commit -m "Story 182: Fix benchmarks for speed"


12. rename file

git mv file_from file_to


13. view complete log:

git log


14. view formatted log: 

git log --pretty=format:"%h - %an, %ar : %s"


15. only last two logs:

git log -2


16. undo previous commit:

git commit --amend


17. Unstaging a file:

git status (follow instructions inside git status)


18. adding remote

git remote add pb git://github.com/paulboone/ticgit.git


19. clone:

git clone ankit@172.3.4.56:/home/ald


20. fetching new info: (only fetches not merge)

git fetch pb (or ankit@172.3.4.56:/home/ald)


21. fetch and merge:

git pull


22. push to remote:

git push [remote-name] [branch-name]


23. rename remote:

git remote rename pb paul


24. remove remote:

git remote rm paul


25. tagging important points in project:

git tag -a v1.4 -m "my version 1.4"


26. tag previous commit:

git tag -a v1.2 9fceb02 (9fceb02 refers to part of commit checksum)


27. push tags as well with files:

git push origin --tags


28. branching:

git branch testing


29. switching between branch:

git checkout testing


30.switch to master branch:

git checkout master


31. create and switch to a file:

git checkout -b iss53


32. merging branches into master:

git merge hotfix


33. deleting branch:

git branch -d hotfix


34. listing of branch:

git branch


35. which branches are merged:

git branch --merged


36. branches not merged:

git branch --no-merged


37. basing new branch on some other branch:

git checkout -b serverfix origin/serverfix


