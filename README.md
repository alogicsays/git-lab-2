# git-lab

git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main

mkdir git-lab && cd git-lab
git init

echo "# Git Lab" > README.md
printf "print('Hello Git')\n" > app.py

git status
git add README.md app.py
git commit -m "Initial commit"
git log --oneline

Step 2: Connect to your EXISTING GitHub repository
Use your actual GitHub URL:
git remote add origin https://github.com/alogicsays/git-lab.git
git remote -v
git push -u origin main

# STEP 3: Clone repository

cd ~
git clone https://github.com/octocat/Hello-World.git
ls Hello-World

git clone https://github.com/USERNAME/git-lab.git teammate
cd teammate
git log --oneline


# STEP 4: Teammate commits and pushes

cd ~/teammate
git config user.name "Student Two"

echo "Contributor: Student Two" >> README.md
git commit -am "Add contributor line"
git push


# STEP 5: Fetch and Pull

cd ~/git-lab

git fetch origin
git status
git log --oneline main..origin/main
git pull origin main
cat README.md


# STEP 6: Branch, Checkout and Merge

git checkout -b feature-login

printf "def login():\n  return 'OK'\n" > login.py

git add login.py
git commit -m "Add login feature"

git branch
git checkout main
ls
git merge feature-login
ls


# STEP 7: Reset

echo "temp line" >> app.py
git commit -am "Wrong commit"

git log --oneline
git reset --soft HEAD~1
git status --short

git reset --hard HEAD
git status --short
git log --oneline


# STEP 8: Delete

git push origin feature-login

git branch -d feature-login
git push origin --delete feature-login

git rm login.py
git commit -m "Delete login.py"
git push origin main

git branch -a
