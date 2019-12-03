Welcome to the GitFast1 wiki!


1. Branching is the powerful feature in Git.

28  pwd
   29  dir
   30  cd Documents/GI*
   31  ls -l
   32  ls -al
   33  git clone https://github.com/mksvemuri/Python_Programming.git
   34  la
   35  ls
   36  ls -l
   37  cd Python_Programming
   38  ls -l
   39  cd 30Nov_2.py
   40  more 30Nov_2.py
   41  git branch 01Dec2019_Branch (Creating a branch)
   42  ls
   43  ls -l
   44  ls -al
   45  git branch
   46  git checkout 01Dec2019_Branch (Moving to the branch)
   47  ls
   48  git branch (display all branches)
   49  vi 30Nov_2.py
   50  cat 30Nov_2.py
   52  git diff master..01Dec2019_Branch (to compare and see changes)
   53  git add .
   55  git status
   56  git commit
   57  git status
   58  git commit -m "commit on 02 Dec 2019"
   59  git config --global user.email "mksvemuri@gmail.com"
   60  git config --global user.name "Mohan Krishna Vemuri"
   61  git commit -m "My commit on 02 Dec 2019"
   62  git status
   63  git checkout master
   64  git status
   65  git branch
   66  cat 01Dec*
   67  ls
   68  cat 30Nov_2.py
   69  git checkout 01Dec2019_Branch
   70  ls
   71  ls -lrt
   72  cat 30Nov_2.py
   73  git diff master..01Dec2019_Branch
   74  git merge 01Dec2019_Branch (changes in branch will merged in master)
   75  git checkout master
   76  git merge 01Dec2019_Branch
   77  history 50
