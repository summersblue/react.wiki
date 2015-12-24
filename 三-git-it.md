#1 get git
Step: Configure Git
git --version
git config --global user.name "summersblue"
$ git config --global user.email "467278709@qq.com"
#2 REPOSITORY
Step: Create a Repository
$ mkdir hello-world
$ cd hello-world
$ git init
git status
git-it verify
#3 COMMIT TO IT

Step: Create a New File
echo 'hello' > readme.txt
Step: Status, Add and Commit Changes
$git status
$ git add readme.txt // git add .

Step: Make More Changes
echo 'another line ' >> readme.txt
git diff
 $ git commit -m "git record,hello,20151224"

#4 GITHUBBIN
Step: Create a GitHub Account
git config --global user.username denny

#5 REMOTE CONTROL
Step: Create a Remote Repository
Step: Connect your Local to your Remote
$ git remote add origin https://github.com/summersblue/hello-word.git
Step: Push Work to your Remote
$ git push origin master

Tips

Add remote connections
$ git remote add <REMOTENAME> <URL>
Set a URL to a remote
$ git remote set-url <REMOTENAME> <URL>
Pull in changes
$ git pull <REMOTENAME> <BRANCHNAME>
View remote connections
$ git remote -v
Push changes
$ git push <REMOTENAME> <BRANCH>

#6 FORKS AND CLONES 
Step: Fork Patchwork Repository
Step: Clone Fork Locally
$ cd ..
$ git clone <URLFROMGITHUB>
git clone https://github.com/summersblue/patchwork.git
cd patchwork
Step: Connect to the Original Repository
$ git remote add upstream https://github.com/jlord/patchwork.git
Tips

Add remote connections
$ git remote add <REMOTENAME> <URL>
View remote connections
$ git remote -v

#7 BRANCHES AREN'T JUST FOR BIRDS

git status
git branch add-summersblue
git checkout add-summersblue
Step: Create a new file
cd contributors
echo 'summersblue' > add-summersblue.txt

Step: Check-in

git status
git add .
git commit -m "add-summersblue.txt"

git push origin add-summersblue
------
Tips

You can create and switch to a branch in one line:
$ git checkout -b <BRANCHNAME>
Create a new branch:
$ git branch <BRANCHNAME>
Move onto a branch:
$ git checkout <BRANCHNAME>
List the branches:
$ git branch
Rename a branch you're currently on:
$ git branch -m <NEWBRANCHNAME>
Verify what branch you're working on
$ git status

-----
#8 IT'S A SMALL WORLD 
Step: Hello, Repo Robot!

#9 PULL, NEVER OUT OF DATE 
Step: What has Reporobot been up to?

git pull origin add-summersblue
------
TIPS

Check Git status
$ git status
Pull in changes from a remote branch
$ git pull <REMOTENAME> <REMOTEBRANCH>
See changes to the remote before you pull in
$ git fetch --dry-run
-----

#10 REQUESTING YOU PULL, PLEASE
Step: Create a pull request


#11 MERGE TADA!  
Step: Merge Locally
$ git checkout gh-pages
$ git merge add-summersblue
git push origin --delete add-summersblue
Step: Pull from Upstream

$ git pull upstream gh-pages

---
Tips

Merge a branch into current branch
$ git merge <BRANCHNAME>
Change the branch you're working on
$ git checkout <BRANCHNAME>
Delete a local branch
$ git branch -d <BRANCHNAME>
Delete a remote branch
$ git push <REMOTENAME> --delete <BRANCHNAME>
Pull from a remote branch
$ git pull <REMOTENAME> <BRANCHNAME>
---