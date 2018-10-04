# Advanced Git Usage

## Branches
Sometimes, you'll make a change that you really regret, and need to revert. With one developer, and developing a single feature at a time, that's usually enough.

What happens when there's more than one person, working on more than one feature? What happens when one developer needs to revert their changes, but that would result in losing changes made by another?

Branches act as a parallel, separate code repository; changes made on one branch are not reflected in other branches. Branches can be created, destroyed, or reverted without affecting any other work. When using branches, a new branch is generally created for some new subsystem that may or may not work with the code base. After satisfactory development on that branch, the branch is merged into the main branch.

To create a branch:
```shell
git branch foo
```

To switch to another branch:
```shell
git checkout foo
```

To merge:
```shell
git merge foo    # Merges changes made in branch foo into the current branch
```

## Blame
Ever want to know who indented with tabs or didn't include a function header?

```shell
git blame example.c
```

Just make sure no one [blames someone else](https://github.com/jayphelps/git-blame-someone-else).