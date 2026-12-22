## Basic commands 
1. cp ---> copy file 
2. mv ---> move files (cut)
3. rm ---> removes files 


<img width="1470" height="956" alt="Screenshot 2026-12-22 at 8 58 13 PM" src="https://github.com/user-attachments/assets/9a227cac-77c4-40dd-a55c-a905ce8402ce" />

<img width="1470" height="956" alt="Screenshot 2026-12-22 at 9 06 36 PM" src="https://github.com/user-attachments/assets/2afb5d3b-165c-4ca8-9cb7-31c30b88da10" />

---

# Linux practical: paths and file commands

## Absolute and relative paths

A **path** is the address of a file or folder. An absolute path gives the full address. A relative path gives directions from where you are now.

```text
/                      (root directory: the top of everything)
└── root               (home folder of the root user, also written ~)
    └── practice
        ├── notes
        │   └── day1.txt
        └── backup
```

| | Absolute path | Relative path |
| --- | --- | --- |
| Starts from | The root `/` | Your current folder |
| Example | `/root/practice/notes/day1.txt` | `notes/day1.txt` (when you are in `practice`) |
| Works from any folder? | Yes | No |

- `pwd` shows the folder you are in now.
- `cd foldername` moves into a folder.
- `ls` lists what is inside a folder.
- `.` means the current folder, and `..` means the folder one level up.
- `~` is a shortcut for your home folder. The shell turns it into an absolute path.

## The five commands

| Command | What it does | Example |
| --- | --- | --- |
| `mkdir` | Makes a folder | `mkdir notes` |
| `touch` | Creates an empty file (an existing file only gets a new timestamp) | `touch a.txt` |
| `cp` | Copies; the original stays | `cp a.txt b.txt` |
| `mv` | Moves or renames; the old name disappears | `mv b.txt c.txt` |
| `rm` | Deletes | `rm c.txt` |

**Be careful:** `rm` does not use a recycle bin, so deleted files are hard or impossible to recover. `cp` and `mv` can silently overwrite a file with the same name. Add `-i` (for example `rm -i`) to be asked first.

## 10 practical tasks

Do these in order in a Linux terminal, logged in as the root user. Type one line at a time.

### Task 1: Make your practice folder

```bash
mkdir ~/practice
cd ~/practice
pwd
```

`mkdir` creates the folder and `cd` enters it. `pwd` prints its absolute path, such as `/root/practice`. If `mkdir` says the folder already exists, use another name so your old files stay safe.

### Task 2: Make two folders

```bash
mkdir notes backup
ls
```

One `mkdir` can make several folders. These are relative paths, so they are created inside `practice`.

### Task 3: Create a file with a relative path

```bash
touch notes/day1.txt
ls notes
```

`notes/day1.txt` means: from here, go into `notes`, then create `day1.txt`.

### Task 4: Create a file with an absolute path

```bash
touch /root/practice/notes/day2.txt
ls notes
```

Replace `/root/practice` with what `pwd` showed in Task 1. This address works from any folder.

### Task 5: Copy a file

```bash
cp notes/day1.txt backup/
ls notes backup
```

The pattern is `cp source destination`. `day1.txt` is now in both folders.

### Task 6: Copy with a new name, using `..`

```bash
cd backup
cp ../notes/day2.txt day2_copy.txt
ls
```

`..` goes up to `practice`, then the path goes down into `notes`. The copy is saved here in `backup`.

### Task 7: Rename a file

```bash
mv day1.txt day1_old.txt
ls
```

Stay in `backup`. Using `mv` within the same folder renames the file.

### Task 8: Move a file

```bash
cd ..
mv backup/day2_copy.txt notes/
ls notes backup
```

`cd ..` takes you back to `practice`. The file leaves `backup` and appears in `notes`.

### Task 9: Delete a file safely

```bash
rm -i notes/day2_copy.txt
ls notes
```

`-i` asks before deleting. Type `y` and press Enter.

### Task 10: Make and delete a folder tree

```bash
mkdir -p temp/old
touch temp/old/junk.txt
ls temp/old
rm -r temp
ls
```

`mkdir -p` creates the parent folder `temp` and the folder `old` inside it. `rm -r` deletes a folder and everything inside it, so check the name before pressing Enter.

## Check your result

Run `ls -R` inside `practice`. You should have these files and folders:

```text
notes:   day1.txt  day2.txt
backup:  day1_old.txt
```
