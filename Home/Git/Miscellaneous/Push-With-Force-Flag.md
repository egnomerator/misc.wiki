## The command

```
# generic
git push origin <your_branch_name> --force
# or
git push origin <your_branch_name> -f

# specific repo by url
git push <URL> --force
```

## Sources

[SO source](https://stackoverflow.com/questions/5509543/how-do-i-properly-force-a-git-push)

[Rewrite history already pushed to remote](http://betamode.de/2017/02/14/git-how-to-rewrite-history-on-commits-that-you-already-pushed-to-the-remoteorigin/)

## General Information

There are some git operations that cause changes which require pushing with the force flag to apply those changes to the remote repository.
- e.g. git operations that re-write public history (as apposed to re-writing local-only history)

note: pushing with the force flag requires special permission on that remote repository
