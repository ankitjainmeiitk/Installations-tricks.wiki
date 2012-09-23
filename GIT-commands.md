- install:

apt-get install git-core


- username:

git config --global user.name "John Doe"


- email:

git config --global user.email johndoe@example.com


- editor:

git config --global core.editor vim


- checkin config settings:

git config --list


- initialise new directory:

git init


- add directories

git add


- checking status:

git status


- ignoring files/folder (.gitignore file)

sample:

# a comment this is ignored

*.a no .a files

# but do track lib.a, even though you’re ignoring .a files above

!lib.a

# ignore all files in the build/ directory

build/

# ignore doc/notes.txt, but not doc/server/arch.txt

doc/*.txt #


- differential change:

git diff


- commit:

git commit -m "Story 182: Fix benchmarks for speed"


- rename file

git mv file_from file_to


- view complete log:

git log


- view formatted log: 

git log --pretty=format:"%h - %an, %ar : %s"


- only last two logs:

git log -2


- undo previous commit:

git commit --amend


- Unstaging a file:

git status (follow instructions inside git status)


- adding remote

git remote add pb git://github.com/paulboone/ticgit.git


- clone:

git clone ankit@172.3.4.56:/home/ald


- fetching new info: (only fetches not merge)

git fetch pb (or ankit@172.3.4.56:/home/ald)


- fetch and merge:

git pull


- push to remote:

git push [remote-name] [branch-name]


- rename remote:

git remote rename pb paul


- remove remote:

git remote rm paul


- tagging important points in project:

git tag -a v1.4 -m "my version 1.4"


- tag previous commit:

git tag -a v1.2 9fceb02 (9fceb02 refers to part of commit checksum)


- push tags as well with files:

git push origin --tags


- branching:

git branch testing


- switching between branch:

git checkout testing


- switch to master branch:

git checkout master


- create and switch to a file:

git checkout -b iss53


- merging branches into master:

git merge hotfix


- deleting branch:

git branch -d hotfix


- listing of branch:

git branch


- which branches are merged:

git branch --merged


- branches not merged:

git branch --no-merged


- basing new branch on some other branch:

git checkout -b serverfix origin/serverfix


