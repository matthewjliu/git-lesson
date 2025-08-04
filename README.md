# Git Lesson

This lesson covers the basics of version control.

This is part of the first lesson for chem 280. 

To make a commit (or "version" or "checkpoint") of your project, follow this procedure:
1. Make changes to your project in VS Code
2. After saving your code, tell git you are ready to create a checkpoing of the files by using the `git add` command and list the files.
3. Create a checkpoint using `git commit -m "message about what you did"` 

## Adding Featuers
Features should be developed on branches. To create and switch to a branch, use the command: 

```
git switch -c new_branch_name
``` 

To switch to an existing branch, use 

```
git switch existing_branch_name
```
