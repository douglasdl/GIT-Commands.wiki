If you delete some information from a file and want to recover them.
```sh
    git restore <file>
```

If you staged a file and want to cancel it (new command).
```sh
    git restore --staged <file>
```

If you staged a file and want to cancel it (old command).
```sh
    git reset HEAD <file>
```

Remove all staged files (new command).
```sh
    git restore --staged .
```

Remove all staged files (old command).
```sh
    git reset HEAD .
```