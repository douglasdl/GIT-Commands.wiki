## Bug Fix

Check versions (List by Tag)
```sh
    git tag
```
Check versions (List by Hash)
```sh
    git log --oneline
```

Go to a specific version
```sh
    git checkout <tag_or_hash>
```

Create a new branch to start edit
```sh
    git checkout -b feature-bugfix <tag_or_hash>
```

Add your modifications
```sh
    git add .
```

Commit your modifications
```sh
    git commit -m "Finish bugfix."
```

Generate a new version
```sh
    git tag -a <tag> -m "Version <tag>, bugfix."
```

Checkout to develop/main/master branch.
```sh
    git checkout develop
```

Merge the version <tag> to the branch you are checked out (develop/main/master)
```sh
    git merge <tag>
```

Solve the conflicts. And commit it again.