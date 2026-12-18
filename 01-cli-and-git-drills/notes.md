# CLI Basics: Core Commands

```bash
# pwd: "print working directory". Shows the full path of the folder you are in.
pwd

# ls -la: lists the contents of the current folder.
#   -l  long format (permissions, owner, size, modified date)
#   -a  include hidden files (names that start with a dot, like .git)
ls -la

# cd: "change directory". Moves you into another folder.
cd projects        # go into the "projects" folder
cd ..              # go up one level to the parent folder
cd ~               # go to your home folder
cd -               # go back to the folder you were in before

# mkdir: "make directory". Creates a new folder.
mkdir drills
mkdir -p a/b/c     # -p creates any missing parent folders along the way

# touch: creates an empty file, or updates the timestamp of an existing one.
touch notes.txt

# cp: "copy". Copies a file or folder to a new location.
cp notes.txt notes-backup.txt   # copy a file
cp -r drills drills-copy        # -r copies a folder and everything inside it

# mv: "move". Moves a file or folder, and is also how you rename one.
mv notes-backup.txt drills/     # move a file into the drills folder
mv old-name.txt new-name.txt    # rename a file

# rm: "remove". Deletes files permanently (there is no recycle bin).
rm notes.txt
rm -r drills-copy               # -r deletes a folder and its contents
# Be careful with rm -rf: it deletes without asking and cannot be undone.

# cat: "concatenate". Prints a file's contents to the terminal.
cat notes.txt
cat a.txt b.txt                 # prints several files one after another

# echo: prints text to the terminal.
echo "hello"                    # prints: hello
echo "hello" > notes.txt        # > writes the text into a file (replaces what was there)
echo "world" >> notes.txt       # >> adds the text to the end of a file (keeps what was there)

# grep: searches text for lines that match a pattern.
grep "hello" notes.txt          # show lines in notes.txt containing "hello"
grep -i "hello" notes.txt       # -i ignores upper/lower case
grep -n "hello" notes.txt       # -n shows line numbers
grep -r "hello" .               # -r searches every file in this folder and below
```
