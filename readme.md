#o Linux and Git Command Cheat Sheet
## Linux Commands

### pwd
Prints the full path of the directory you are currently in.

```bash
ipwd
```

### ls
Lists directory contents. The -l flag shows permissions and sizes, -a shows hidden files.

```bash
ls -la
```
### mkdir
Creates a directory. The -p flag creates missing parent folders.

```bash
mkdir -p projects/linux/notes
```
### cp
Copies a file. The -r flag is required to copy a directory.

```bash
cp notes.txt backup.txt
```
### mv
Moves a file, and because renaming is the same operation, it also renames files.

```bash
mv oldname.txt newname.txt
```
### rm
Deletes files permanently. The -r flag deletes a directory and everything inside it.

```bash
rm -r old_project/
```
### chmod
Changes file permissions. Read is 4, write is 2, execute is 1, added per owner, group, and others.

```bash
chmod 755 script.sh
```
## Git Commands

### git init
Creates a new Git repository in the current directory.

```bash
git init
```
### git status
Shows which files are modified, staged, and untracked.

```bash
git status
```
### git add
Stages changes so they will be included in the next commit.

```bash
git add readme.md
```
### git commit
Saves staged changes to the repository history with a message.

```bash
git commit -m "Add chmod command"
```
### git branch
Lists branches, or creates one when you give it a name.

```bash
git branch feature-notes
```
### git checkout
Switches branches. The -b flag creates and switches in one step.

```bash
git checkout -b feature-notes
```
### git merge
Brings another branch into the branch you are currently on.

```bash
git merge --no-ff feature-notes
```
### git push
Uploads local commits to GitHub. The -u flag links the branch on the first push.

```bash
git push -u origin main
```
By Oseghale Akhimien




