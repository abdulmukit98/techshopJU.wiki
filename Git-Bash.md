Install Git-Bash (https://git-scm.com/downloads)

### Authentication
```
git config --global user.name "Your name"
git config --global user.email "Your emaill"

```
### Clone a repository
```
git clone "repository url"
git clone --branch "branchName" "branch url"

EX:
git clone https://github.com/abdulmukit98/abdulmukit98.github.io.git
git clone --branch orderPCB https://github.com/abdulmukit98/techshopJU.git
```

### Check status
```
git status
git diff
```

### Git push
```
git add --all
git commit -m "what is done"

git push -u origin "branch name"
** git push -u origin main
** git push -u origin orderPCB