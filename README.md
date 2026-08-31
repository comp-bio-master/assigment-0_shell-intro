# Assignment 0: Introduction to the Command Line

In this assignment you will learn the basic Bash commands needed to work with files and directories from a terminal. You will work **entirely inside a local clone of this GitHub repository** and, when you are finished, use Git to submit your work back to GitHub.

This is your first command-line assignment. The goal is not to memorize every command. The goal is to learn how to tell the computer where you are, see what is around you, move through directories, create and organize files, and save your work with Git.

## What you will do

Work through the sections below **in order**. Keep this `README.md` open in your web browser on GitHub and keep your Bash terminal open beside it.

1. Confirm that your computer is prepared.
2. Clone your personal assignment repository to your laptop.
3. Learn how shell commands are structured.
4. Navigate the supplied `shell-lesson-data` directory.
5. Create and organize a new `student-work` directory using `mkdir`, `nano`, `cp`, `mv`, globs, and `rm`.
6. Compare your final directory structure with the self-check.
7. Use `git add`, `git commit`, and `git push` to submit the assignment.

> **Important:** Your GitHub repository and the cloned copy on your laptop are two different copies. You will do the work on the **clone on your laptop**. Your changes do not appear on GitHub until you commit and push them at the end.

---

<details>
<summary><strong>0. Computer Preparation</strong></summary>

## Computer Preparation

You completed the course computer setup in lecture. Before starting, refer back to the [Computer Setup Checklist](https://github.com/tamucc-comp-bio/classroom_repo_2026/blob/main/resources/computer_setup_checklist.md) if you are unsure whether your computer is ready.

For this assignment:

- **Windows:** open **Ubuntu in Windows Terminal**. Do not use PowerShell or Command Prompt.
- **Mac:** open **Terminal**.

We will use **Bash** for everyone. In your terminal, type:

```bash
bash
```

and press **Enter/Return**.

Check that Git is available:

```bash
git --version
```

You should see a Git version number. The exact version may differ among computers.

We will also use the Nano text editor later. Check that it opens:

```bash
nano --version
```

You should see Nano version information. If either `git` or `nano` produces `command not found`, resolve that problem before continuing.

### A few terminal survival skills

These work in Bash on both Mac and Ubuntu:

- **Up Arrow**: recall a command you typed previously.
- **Tab**: complete a file or directory name when possible. Use this often; it prevents typing errors.
- **Ctrl+C**: cancel a command that you do not want to continue.
- **Ctrl+L**: clear the terminal screen. This does not delete anything.

</details>

---

<details>
<summary><strong>1. Clone Your Assignment Repository</strong></summary>

## Clone Your Assignment Repository

When you accepted this GitHub Classroom assignment, GitHub created a personal assignment repository for you. You now need to make a **clone** of that repository on your laptop.

### Step 1: copy the SSH address of your personal repository

On the GitHub webpage for **your personal Assignment 0 repository**:

1. Click the green **Code** button.
2. Select **SSH**.
3. Copy the SSH address.

It will look generally like this:

```text
git@github.com:comp-bio-master/some-assignment-name-yourusername.git
```

Your actual repository name will be different. **Copy the address from your own GitHub page rather than copying the example above.**

### Step 2: go to your home directory

Run:

```bash
cd ~
```

> **Computer-specific location:** `~` is a shortcut for *your home directory*. Its full absolute path is different on different computers and for different users. That difference is expected. We use `~` here so that the command works regardless of the actual home-directory name.

### Step 3: clone the repository

In the terminal, type:

```text
git clone 
```

Do **not** press Enter yet. Paste the SSH address you copied from GitHub, type a space, and then type:

```text
assignment-0
```

The completed command will therefore have this structure:

```text
git clone YOUR-COPIED-SSH-ADDRESS assignment-0
```

The final `assignment-0` tells Git to give the clone the same simple directory name on every student's laptop, even though everyone's GitHub repository has a different name.

Press **Enter**. Git should download the repository.

Now enter the cloned repository:

```bash
cd assignment-0
```

From this point through the end of the assignment, **all work will remain inside this repository**.

### Checkpoint

Run:

```bash
pwd
```

The result will be an absolute path that is specific to your computer, but it should **end with**:

```text
/assignment-0
```

For example, the part before `/assignment-0` will differ among students. **Do not try to make the beginning of your path match someone else's computer.**

Now run:

```bash
ls
```

You should see at least:

```text
README.md  shell-lesson-data
```

If you stop working and return to the assignment later, open Bash and return to the repository with:

```bash
cd ~/assignment-0
```

</details>

---

<details>
<summary><strong>2. The Shell and the Anatomy of a Command</strong></summary>

## The Shell

The **shell** is a program that reads commands that you type and asks the operating system to carry them out. Bash is the shell we are using in this course.

The text waiting for you in the terminal is called the **prompt**. Your prompt may look different from somebody else's. You do **not** type the prompt itself. You type the command after it and press Enter.

For example, when this assignment shows:

```bash
pwd
```

type only `pwd`.

### The basic syntax of a shell command

Most shell commands follow this general pattern:

```text
command  options  arguments
```

Consider:

```bash
ls -lh shell-lesson-data
```

This has three parts:

| Part | Example | Meaning |
|---|---|---|
| command | `ls` | the program to run |
| option(s) | `-lh` | modify how the program behaves |
| argument | `shell-lesson-data` | the thing the command should act on |

Options often begin with `-`. Short options can often be combined, so:

```text
-lh
```

combines `-l` and `-h`.

Arguments are often file names, directory names, or paths.

Not every command needs options or arguments. For example:

```bash
pwd
```

works by itself.

### `pwd`: print working directory

At any moment, the shell has a **current working directory**. Think of this as the directory where you are currently standing.

Run:

```bash
pwd
```

`pwd` means **print working directory**.

Your output should end with:

```text
/assignment-0
```

The absolute path before that is computer-specific. We will avoid relying on it.

### `ls`: list files and directories

Run:

```bash
ls
```

`ls` lists the contents of the current working directory.

Now run:

```bash
ls -lh
```

The options mean:

- `-l` = **long** listing with additional information about each item.
- `-h` = display file sizes in **human-readable** units such as K, M, and G when appropriate.

The ownership, permission, date formatting, and some other details in a long listing can differ slightly among computers. You do not need your columns to look exactly like another student's columns.

A combination I use frequently is:

```bash
ls -ltrh
```

Here:

- `-l` gives the long listing.
- `-t` sorts by modification time.
- `-r` reverses the normal sort order, putting older items first and newer items toward the bottom.
- `-h` makes file sizes easier to read.

Another useful command is:

```bash
ls -lhd */
```

Here:

- `-l` gives a long listing.
- `-h` gives human-readable sizes.
- `-d` asks `ls` to list directories themselves rather than listing their contents.
- `*/` is a shell pattern that matches directories in the current location. We will return to these patterns later.

### `man`: ask the computer for the manual

Unix commands usually have built-in documentation called **manual pages** or **man pages**.

Run:

```bash
man ls
```

You are now reading the manual page for `ls`.

- Use the **Up/Down Arrow** keys or **Page Up/Page Down** to move through it.
- Press **q** to quit the manual page and return to the shell.

The exact `ls` manual page can differ slightly between Mac and Ubuntu because the operating systems ship slightly different implementations of some commands. The fundamental commands and options used in this assignment work on both systems.

Once you know a command name, `man` is one of the first places to look when you need to understand its options or syntax.

</details>

---

<details>
<summary><strong>3. Navigating Files and Directories</strong></summary>

## Navigating Files and Directories

A **directory** is the command-line term for a folder. Directories can contain files and other directories, producing a branching directory tree.

For the rest of this assignment we will use **relative paths** whenever possible. A relative path describes a location relative to where you are currently standing. This makes the same commands work on everyone's computer.

An **absolute path** describes a location starting from the top of a computer's filesystem. Absolute paths differ among computers, so we will not use them for the assignment data.

### Enter `shell-lesson-data`

You should currently be in the root of `assignment-0`.

Run:

```bash
cd shell-lesson-data
```

`cd` means **change directory**.

Check where you are:

```bash
pwd
```

Your path should now end with:

```text
/assignment-0/shell-lesson-data
```

Again, whatever appears before `/assignment-0` is specific to your computer.

List only the directories immediately below your current location:

```bash
ls -lhd */
```

You should see these two directories:

```text
exercise-data/
north-pacific-gyre/
```

### Move deeper into the directory tree

Enter `exercise-data`:

```bash
cd exercise-data
```

Look at the directories there:

```bash
ls -lhd */
```

You should see:

```text
alkanes/
animal-counts/
creatures/
writing/
```

There is also a file named `numbers.txt`, which is not shown by `*/` because it is a file rather than a directory.

Run:

```bash
ls -lh
```

Now you should see both the directories and `numbers.txt`.

Enter the `creatures` directory:

```bash
cd creatures
```

List its contents:

```bash
ls -lh
```

You should see:

```text
basilisk.dat
minotaur.dat
unicorn.dat
```

### `..`: the parent directory

The special path:

```text
..
```

means **the parent directory**, or one level above your current location.

Run:

```bash
cd ..
```

Then:

```bash
pwd
```

You should be back in `exercise-data`.

### `.`: the current directory

The special path:

```text
.
```

means **the current directory**.

Run:

```bash
pwd
cd .
pwd
```

The two `pwd` results should be identical because `cd .` means "change into the directory I am already in."

It may seem pointless now, but `.` becomes very useful when it is used as an argument to commands such as `cp`.

### Paths can contain several levels

From `exercise-data`, move directly into its sibling directory `north-pacific-gyre`:

```bash
cd ../north-pacific-gyre
```

Read the path from left to right:

1. `..` = go up from `exercise-data` to `shell-lesson-data`.
2. `/` = then continue into another directory.
3. `north-pacific-gyre` = enter that directory.

Run:

```bash
pwd
```

Your path should end with:

```text
/assignment-0/shell-lesson-data/north-pacific-gyre
```

Look at the files:

```bash
ls -lh
```

Now return to `shell-lesson-data`:

```bash
cd ..
```

and then return to the root of the assignment repository:

```bash
cd ..
```

Confirm:

```bash
pwd
```

Your path should end with:

```text
/assignment-0
```

### Key idea

The commands above did **not** depend on the absolute location of your home directory. Once you entered the repository, all of our paths were relative to the repository's own directory structure.

</details>

---

<details>
<summary><strong>4. Working With Files and Directories</strong></summary>

## Working With Files and Directories

You have explored the supplied data. Now you will create a small organized workspace **inside `shell-lesson-data`** while learning how to create, copy, move, rename, edit, and remove files.

We will leave the original supplied data unchanged. Everything you create will go into a new directory named `student-work`.

You should currently be in the root of `assignment-0`.

### `mkdir`: create directories

Create the new workspace:

```bash
mkdir shell-lesson-data/student-work
```

Enter it:

```bash
cd shell-lesson-data/student-work
```

Check your location:

```bash
pwd
```

Your path should end with:

```text
/assignment-0/shell-lesson-data/student-work
```

Create three directories at once:

```bash
mkdir data notes backup
```

`mkdir` can accept more than one directory name as arguments.

Now create three directories inside `data`:

```bash
mkdir data/counts data/alkanes data/gyre
```

Check your work:

```bash
ls -lhd */
```

You should see:

```text
backup/
data/
notes/
```

### `nano`: create and edit a text file

We will create a short notes file.

Run:

```bash
nano notes/shell-notes.txt
```

Nano will open inside the terminal. Type the following three lines:

```text
Assignment 0
I am learning to work at the command line.
This file was created with nano.
```

At the bottom of Nano you will see shortcuts such as `^O` and `^X`. In Nano, `^` means the **Control** key.

To save and exit:

1. Press **Ctrl+O** to write the file.
2. Press **Enter** to accept the filename.
3. Press **Ctrl+X** to exit Nano.

Back at the shell, verify that the file exists:

```bash
ls -lh notes
```

### `cp`: copy a file

The original animal-count data are here relative to your current location:

```text
../exercise-data/animal-counts/animals.csv
```

Copy that file into your new `data/counts` directory:

```bash
cp ../exercise-data/animal-counts/animals.csv data/counts/
```

The general pattern is:

```text
cp SOURCE DESTINATION
```

Check the copy:

```bash
ls -lh data/counts
```

The original file still exists in `exercise-data`; `cp` made a second copy.

### `mv`: move or rename a file

Rename your copied file to make its purpose clearer:

```bash
mv data/counts/animals.csv data/counts/animal-counts.csv
```

The general pattern is:

```text
mv OLD-LOCATION NEW-LOCATION
```

When the old and new locations are in the same directory, `mv` effectively **renames** the file.

Check:

```bash
ls -lh data/counts
```

You should now see `animal-counts.csv` rather than `animals.csv`.

> **Caution:** `mv` can overwrite a file with the same destination name. Always pay attention to both arguments.

### `cp -r`: copy a directory and everything inside it

A directory contains other items, so copying a directory requires the recursive option `-r`.

Copy the entire original `creatures` directory into `backup`:

```bash
cp -r ../exercise-data/creatures backup/
```

Check it:

```bash
ls -lh backup/creatures
```

Now rename the copied directory:

```bash
mv backup/creatures backup/creatures-original
```

Check again:

```bash
ls -lhd backup/*/
```

The original `../exercise-data/creatures` directory has not changed. You have created and renamed a separate copy.

### Globs: patterns that match filenames

Typing every filename individually becomes tedious. Bash can match filenames using **globs**, sometimes called wildcards.

The most common glob characters are:

| Glob | Meaning |
|---|---|
| `*` | zero or more characters |
| `?` | exactly one character |
| `[AB]` | exactly one character from the set inside the brackets; here, `A` or `B` |

An important detail is that **Bash expands the glob before the command runs**. The command receives the matching filenames.

#### `*`: match many characters

The `alkanes` directory contains several files ending in `.pdb`. Copy all of them into your workspace with one command:

```bash
cp ../exercise-data/alkanes/*.pdb data/alkanes/
```

Here, `*.pdb` means "every filename ending in `.pdb`."

Check the result:

```bash
ls -lh data/alkanes
```

You should see six `.pdb` files.

#### `?`: match exactly one character

Look first at the files that match this pattern:

```bash
ls ../north-pacific-gyre/NENE02040?.txt
```

The `?` matches the single character immediately before `.txt`, so the pattern matches:

```text
NENE02040A.txt
NENE02040B.txt
NENE02040Z.txt
```

Now copy those three files:

```bash
cp ../north-pacific-gyre/NENE02040?.txt data/gyre/
```

#### `[AB]`: choose among specific characters

Preview another pattern:

```bash
ls ../north-pacific-gyre/NENE01729[AB].txt
```

This matches only:

```text
NENE01729A.txt
NENE01729B.txt
```

Copy them:

```bash
cp ../north-pacific-gyre/NENE01729[AB].txt data/gyre/
```

Check your growing `gyre` directory:

```bash
ls -lh data/gyre
```

### Use `.` as the current location

Enter your new `gyre` directory:

```bash
cd data/gyre
```

Confirm where you are:

```bash
pwd
```

Now run:

```bash
ls .
```

Because `.` means the current directory, this is equivalent to running `ls` without an argument.

Copy one additional source file **into the current directory**:

```bash
cp ../../../north-pacific-gyre/NENE01812A.txt .
```

The final `.` is the destination. It means "put the copy right here."

Check:

```bash
ls -lh
```

You should now have six `.txt` files in this directory.

Return to `student-work`:

```bash
cd ../..
```

Check:

```bash
pwd
```

Your path should again end with:

```text
/assignment-0/shell-lesson-data/student-work
```

### `rm`: remove a file

Unlike moving a file to the Trash/Finder/Recycle Bin, `rm` normally removes a file **immediately**. There is no command-line trash can to rescue it from.

We will practice only on a temporary copy.

First create the temporary file:

```bash
cp ../exercise-data/numbers.txt temporary-numbers.txt
```

Verify it exists:

```bash
ls -lh
```

Now remove only that temporary copy:

```bash
rm temporary-numbers.txt
```

List the directory again:

```bash
ls -lh
```

`temporary-numbers.txt` should be gone.

> **Caution:** Be especially careful when combining `rm` with globs. A pattern such as `*.txt` can match many files at once. A good habit is to preview a glob with `ls` before using the same pattern with a command that can destroy or overwrite data. Do not experiment with `rm *` or `rm -r` in this assignment.

### What you have accomplished

Without changing the supplied source data, you have now:

- created a directory hierarchy with `mkdir`;
- created and edited a text file with `nano`;
- copied a file with `cp`;
- renamed files and directories with `mv`;
- copied a whole directory with `cp -r`;
- selected groups of files with `*`, `?`, and `[AB]` globs;
- used `.` and `..` in relative paths; and
- safely removed a temporary file with `rm`.

</details>

---

<details>
<summary><strong>5. Self Check: Does Your Directory Tree Match?</strong></summary>

## Self Check

If you followed the commands above, the original supplied data should still be present and a new `student-work` directory should have been added.

You do **not** need the `tree` program installed for this assignment. The diagram below is simply a tree-style picture of the expected result.

Your completed `shell-lesson-data` directory should look like this:

```text
shell-lesson-data/
├── exercise-data/
│   ├── alkanes/
│   │   ├── cubane.pdb
│   │   ├── ethane.pdb
│   │   ├── methane.pdb
│   │   ├── octane.pdb
│   │   ├── pentane.pdb
│   │   └── propane.pdb
│   ├── animal-counts/
│   │   └── animals.csv
│   ├── creatures/
│   │   ├── basilisk.dat
│   │   ├── minotaur.dat
│   │   └── unicorn.dat
│   ├── numbers.txt
│   └── writing/
│       ├── LittleWomen.txt
│       └── haiku.txt
├── north-pacific-gyre/
│   ├── NENE01729A.txt
│   ├── NENE01729B.txt
│   ├── NENE01736A.txt
│   ├── NENE01751A.txt
│   ├── NENE01751B.txt
│   ├── NENE01812A.txt
│   ├── NENE01843A.txt
│   ├── NENE01843B.txt
│   ├── NENE01971Z.txt
│   ├── NENE01978A.txt
│   ├── NENE01978B.txt
│   ├── NENE02018B.txt
│   ├── NENE02040A.txt
│   ├── NENE02040B.txt
│   ├── NENE02040Z.txt
│   ├── NENE02043A.txt
│   ├── NENE02043B.txt
│   ├── goodiff.sh
│   └── goostats.sh
└── student-work/
    ├── backup/
    │   └── creatures-original/
    │       ├── basilisk.dat
    │       ├── minotaur.dat
    │       └── unicorn.dat
    ├── data/
    │   ├── alkanes/
    │   │   ├── cubane.pdb
    │   │   ├── ethane.pdb
    │   │   ├── methane.pdb
    │   │   ├── octane.pdb
    │   │   ├── pentane.pdb
    │   │   └── propane.pdb
    │   ├── counts/
    │   │   └── animal-counts.csv
    │   └── gyre/
    │       ├── NENE01729A.txt
    │       ├── NENE01729B.txt
    │       ├── NENE01812A.txt
    │       ├── NENE02040A.txt
    │       ├── NENE02040B.txt
    │       └── NENE02040Z.txt
    └── notes/
        └── shell-notes.txt
```

The order in which `ls` prints filenames can differ, but the **names and locations** above should match.

If something does not match, use the commands you have learned rather than starting over immediately:

```bash
pwd
ls
ls -lh
ls -lhd */
cd ..
```

Work out where you are and what is present, then correct the specific problem with `mkdir`, `cp`, or `mv` as appropriate.

When your directory structure matches, proceed to the submission section.

</details>

---

<details>
<summary><strong>6. Submit the Assignment With Git</strong></summary>

## Submit the Assignment With Git

Your work currently exists only in the cloned repository on your laptop. To submit it, you will record the new files with Git and then push the commit to GitHub.

There are four useful stages to keep in mind:

```text
files on your laptop
      |
      | git add
      v
staging area
      |
      | git commit
      v
local Git history
      |
      | git push
      v
GitHub
```

### Step 1: return to the root of the repository

You should currently be in:

```text
assignment-0/shell-lesson-data/student-work
```

Move up two levels:

```bash
cd ../..
```

Check:

```bash
pwd
```

The path should end with:

```text
/assignment-0
```

This is important: run Git commands from the assignment repository, not from some unrelated directory on your computer.

### Step 2: inspect your changes with `git status`

Run:

```bash
git status
```

Git should report the new work under `shell-lesson-data/student-work/` as **untracked**.

An untracked file exists on your computer but Git has not yet been told to include it in a commit.

`git status` is safe to run as often as you want. It only reports information; it does not change anything.

### Step 3: stage your assignment files with `git add`

Run:

```bash
git add shell-lesson-data/student-work
```

This tells Git that the contents of `student-work` should be included in your next commit.

Now check again:

```bash
git status
```

The files should now appear under **Changes to be committed**.

This intermediate step is called **staging**.

### Step 4: commit the staged files

A commit records a snapshot of the staged changes in the Git history on your laptop.

Run:

```bash
git commit -m "Complete Assignment 0"
```

The text after `-m` is the commit message. A commit message should briefly describe what the commit contains.

Check again:

```bash
git status
```

After a successful commit, Git should no longer report the `student-work` files as untracked or staged.

### Step 5: push your commit to GitHub

A commit is still local until you send it to GitHub.

Run:

```bash
git push
```

Because you cloned the repository using SSH during the course computer setup, Git should be able to send the commit to your personal GitHub Classroom repository without asking you to configure a new connection.

### Step 6: verify the submission on GitHub

Return to your personal Assignment 0 repository in the web browser and **refresh the page**.

Navigate into:

```text
shell-lesson-data/student-work
```

You should be able to see your new `backup`, `data`, and `notes` directories on GitHub.

Also look at the repository's latest commit. You should see your commit message:

```text
Complete Assignment 0
```

If the files are visible on GitHub, **your assignment has been submitted**. There is no additional Canvas or form submission.

### If you are uncertain, use `git status`

Run:

```bash
git status
```

A completed repository should normally report that your working tree is clean and that your branch is up to date with the remote branch. Exact wording can differ slightly with Git versions.

</details>

---

## Commands introduced in this assignment

| Command | Purpose |
|---|---|
| `pwd` | print the current working directory |
| `ls` | list files and directories |
| `man` | read a command's manual page |
| `cd` | change the current directory |
| `mkdir` | create directories |
| `nano` | edit a text file in the terminal |
| `cp` | copy files |
| `cp -r` | recursively copy a directory |
| `mv` | move or rename files/directories |
| `rm` | remove a file |
| `git status` | show the state of the Git working tree |
| `git add` | stage changes for a commit |
| `git commit` | record a snapshot in local Git history |
| `git push` | send local commits to GitHub |

### Path and glob symbols introduced

| Symbol | Meaning |
|---|---|
| `/` | separates levels in a path |
| `.` | current directory |
| `..` | parent directory |
| `~` | your home directory; used only to locate the cloned repo |
| `*` | glob matching zero or more characters |
| `?` | glob matching exactly one character |
| `[AB]` | glob matching one character from the specified set |

---

### Data attribution

The directory organization and filenames in `shell-lesson-data` are based on the data distributed with **The Carpentries, The Unix Shell** lesson. The Carpentries lesson materials are distributed under the CC BY 4.0 license. This assignment uses the dataset in a repository-centered workflow and replaces the original lesson sequence with course-specific instruction.
