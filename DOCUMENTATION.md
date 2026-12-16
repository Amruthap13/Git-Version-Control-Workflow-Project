# Project Documentation – Git Version Control Workflow

## 1. Introduction

This project was implemented to understand and practice Git version control using GitHub.

The experiment demonstrates how developers maintain project history, work with multiple branches and manage code changes through collaborative workflows.

## 2. Repository Initialization

A local Git repository was initialized using:

```bash
git init
```

Project files were staged and committed:

```bash
git add .
git commit -m "Initial project setup"
```

The local repository was connected to GitHub using a remote repository.

```bash
git remote add origin <repository-url>
```

The main branch was pushed to GitHub.

## 3. Branch Management

Three types of branches were used:

| Branch | Purpose |
|---|---|
| main | Stable project version |
| dev | Development and integration |
| feature | Implementation of new features |

Commands used:

```bash
git checkout -b dev
git push -u origin dev
```

```bash
git checkout -b feature/add-project-info
```

Changes were committed and pushed to the remote feature branch.

## 4. Pull Requests and Merging

Pull Requests were created using GitHub.

Two merging operations were performed:

1. Feature branch merged into dev.
2. Dev branch merged into main.

This workflow demonstrates how changes can be reviewed and integrated before becoming part of the stable branch.

## 5. Git Tags

Git tags were used to identify a specific project version.

An annotated tag was created:

```bash
git tag -a v1.0 -m "First stable release"
```

The tag was pushed to GitHub:

```bash
git push origin v1.0
```

## 6. Git Stash

Git stash was used to temporarily save uncommitted changes.

Commands:

```bash
git stash
git stash list
git stash pop
```

This demonstrates how developers can temporarily store unfinished changes without committing them.

## 7. Merge Conflict Resolution

A merge conflict was intentionally created by modifying the same line in two different branches.

Git identified the conflicting changes during merging.

The conflict was resolved manually by editing the affected file, removing conflict markers and selecting the required content.

The resolved changes were committed.

## 8. Git Ignore

A `.gitignore` file was created to prevent unnecessary files and directories from being tracked.

The following entries were used:

```gitignore
node_modules/
.env
*.log
.DS_Store
.vscode/
```

This helps keep the repository clean and prevents accidental tracking of environment-specific files.

## 9. Verification Commands

The following commands were used to verify the repository:

```bash
git branch -a
git log --oneline --graph --all
git tag
git remote -v
git status
```

These commands help verify branches, commit history, tags, remote configuration and working tree status.

## 10. Conclusion

The experiment provided practical knowledge of Git and GitHub version control.

The implementation covered repository initialization, branching, commits, Pull Requests, merging, tags, stash and merge conflict resolution.

These concepts are essential for collaborative software development and DevOps workflows.
