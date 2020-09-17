# How to work with repository
## Before start
1. Clone this repository to your PC.
```
git clone https://github.com/LazyPride/stm32-esp12f-smart-house.git
```
## Every day work
1. You MUST fetch repo before creating own branches and commits
```
git fetch origin
```

2. Then look at all(remote and local) history
```
git log --oneline --all --graph
```
Branches which name begins with `origin/` are a remote branches. If newer version of `main` branch appears you must merge it with your local `main` branch.
```
git checkout main
git merge origin/main
```

3. After you got a fresh main branch you can create your own branch and do your work
```
git switch -c <your-branch-name>
# or with this command
git checkout -b <your-branch-name>
```

4. Please sign your commits!
```
git commit -s
```

## Branch naming conventions
1. Branch name MUST begin with work type (feat, doc, chore, fix and so on). 
2. Branch name MUST be in lowercase.
3. Words in the branch name MUST be separated with dash `-`.
3. If you are working on an issue please specify issue number in the end of branch name like so `feat-server-http-response-4`, where `4` is an issue number.