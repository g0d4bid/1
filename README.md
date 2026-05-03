mkdir git-task && cd git-task
git init
echo "# Project" > README.md
git add README.md
git commit -m "Initial commit on main"
git checkout -b develop

git checkout -b feature/login
touch login.html && git add . && git commit -m "Add login page structure"
echo "form" >> login.html && git add . && git commit -m "Add login form"
echo "styles" >> login.html && git add . && git commit -m "Style login page"
git checkout develop
git merge feature/login

git checkout -b feature/dashboard
touch dash.js && git add . && git commit -m "Init dashboard script"
echo "data" >> dash.js && git add . && git commit -m "Add data processing"
echo "charts" >> dash.js && git add . && git commit -m "Add visualization"
git checkout develop
git merge feature/dashboard

git checkout -b feature/settings
touch settings.cfg && git add . && git commit -m "Create settings file"
echo "theme=dark" >> settings.cfg && git add . && git commit -m "Add theme setting"
echo "lang=ru" >> settings.cfg && git add . && git commit -m "Add language setting"
git checkout develop
git merge feature/settings

git checkout -b release/1.0

git checkout main
git merge release/1.0

git checkout develop
git merge release/1.0

git checkout main
git tag -a v1.0 -m "Release version 1.0"

git remote add origin https://github.com/g0d4bid/1.git
git branch -M main
git push -u origin --all
git push origin --tags