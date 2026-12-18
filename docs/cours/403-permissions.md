# Unix Permissions

This exercise shows how Unix permissions control who can read, write and execute files. You will do it on the SSH exercise server, where the other users are real people: your classmates.

You will change permissions with the `chmod` command, either in its symbolic mode (e.g. `u+w`) or in its octal mode (e.g. `664`). See [the `chmod` command](/2026/course/402-unix-basics/#the-chmod-command) in Unix Basics for how both modes work.

On this page Table of contents

- [📜 Legend](#legend)
- [❗ Setup](#setup)
- [❗ Read and write your own file](#read-and-write-your-own-file)
  - [❗ A new file](#a-new-file)
  - [❗ Take away your own write permission](#take-away-your-own-write-permission)
  - [❗ Take away your own read permission](#take-away-your-own-read-permission)
  - [❗ Set the permissions back](#set-the-permissions-back)
- [❗ Directories](#directories)
  - [❗ Rename a file you cannot write](#rename-a-file-you-cannot-write)
  - [❗ Take away the directory’s write permission](#take-away-the-directorys-write-permission)
  - [❗ Go through a directory you cannot list](#go-through-a-directory-you-cannot-list)
- [❗ Execute a script](#execute-a-script)
- [❗ Where you are “other”](#where-you-are-other)
  - [❗ Your classmates’ home directories](#your-classmates-home-directories)
  - [❗ Who can read the passwords?](#who-can-read-the-passwords)
- [❗ Decide what others can read](#decide-what-others-can-read)
- [🏁 What have I done?](#what-have-i-done)
- [💥 Troubleshooting](#troubleshooting)
  - [💥 `Permission denied` when I go back into a directory](#permission-denied-when-i-go-back-into-a-directory)
  - [💥 I cannot create or rename anything in `~/permissions`](#i-cannot-create-or-rename-anything-in-permissions)

## 📜 Legend

Parts of this exercise are annotated with the following icons:

- ❗ A task you MUST perform to complete the exercise
- ❓ Optional step that you may perform to make sure that everything is working correctly, or to set up additional tools that are not required but can help you, or optional extra exercises to explore the topic further
- 👾 Advanced tips on how to go further (or challenges!)
- 🏁 The end of the exercise
- 🏛️ The architecture of the software you ran or deployed during this exercise
- 💥 Troubleshooting tips: how to fix common problems you might encounter

## ❗ Setup[](#setup)

🛠️

Connect to the SSH exercise server with your username, as you did in [Hello SSH](/2026/course/104-hello-ssh/).

Create a directory for this exercise in your home directory, and go into it:

``` lumis
$> mkdir ~/permissions
$> cd ~/permissions
```

Warning

Do everything in this directory, and never change the permissions of your home directory itself: you could lock yourself out of it.

Most steps ask you to **predict** what will happen before you run a command. Make your prediction, run the command, then check it. A wrong prediction is the most useful outcome: it shows you exactly what you had not understood yet.

## ❗ Read and write your own file[](#read-and-write-your-own-file)

Start with the most basic permissions, reading and writing, on a file of your own.

### ❗ A new file[](#a-new-file)

Create a file and look at its permissions:

``` lumis
$> echo "Hello" > notes.txt
$> ls -l notes.txt
```

Look at the resulting line. What do the permissions mean? Who owns the file, and what can the owner, the group and others do with it?

🤔Check your answer

``` lumis
$> ls -l notes.txt
-rw-rw-r-- 1 jde jde 6 Oct  8 14:02 notes.txt
```

You own the file (`jde`), and so does your group, also named `jde`, which only you belong to. The owner and the group can read and write (`rw-`), and others can only read (`r--`).

### ❗ Take away your own write permission[](#take-away-your-own-write-permission)

Find and execute the appropriate `chmod` command to remove the write permission of the owner (you) from `notes.txt`.

🔑Solution

``` lumis
$> chmod u-w notes.txt
```

Then try to add a line to the file:

``` lumis
$> echo "World" >> notes.txt
```

Will it work? You are still the owner of the file, after all.

🤔Check your prediction

``` lumis
-bash: notes.txt: Permission denied
```

The permissions of a file apply to its owner too. You can still read it, since you only removed the write permission:

``` lumis
$> cat notes.txt
Hello
```

### ❗ Take away your own read permission[](#take-away-your-own-read-permission)

Find and execute the appropriate `chmod` command to remove the read permission of the owner from `notes.txt` as well.

🔑Solution

``` lumis
$> chmod u-r notes.txt
```

Look at the permissions, then try to read the file:

``` lumis
$> ls -l notes.txt
$> cat notes.txt
```

The group `jde` can still read and write the file, and you are in that group. Can you read it?

🤔Check your prediction

``` lumis
----rw-r-- 1 jde jde 6 Oct  8 14:02 notes.txt
cat: notes.txt: Permission denied
```

Unix checks **only one category** of users: the first one that applies to you. You are the owner, so only the owner’s permissions (`---`) count, and the group’s permissions are never looked at, even though you are in the group.

### ❗ Set the permissions back[](#set-the-permissions-back)

Give `notes.txt` its original permissions back, `rw-rw-r--`, using the `chmod` command either in symbolic or in octal mode.

🔑Solution

``` lumis
$> chmod 664 notes.txt
$> chmod u=rw,g=rw,o=r notes.txt
```

`rw-` is `110` in binary, which is 6, and `r--` is `100`, which is 4.

## ❗ Directories[](#directories)

Directories have the same three permissions as files, but they do not mean quite the same thing. See what each of them allows on a directory.

### ❗ Rename a file you cannot write[](#rename-a-file-you-cannot-write)

Create a file that only its owner can read, and nobody can write:

``` lumis
$> echo "Do not touch" > locked.txt
$> chmod 400 locked.txt
$> ls -l locked.txt
-r-------- 1 jde jde 13 Oct  8 14:05 locked.txt
```

Now try to rename it:

``` lumis
$> mv locked.txt renamed.txt
```

Will it work?

🤔Check your prediction

It works:

``` lumis
$> ls -l
-rw-rw-r-- 1 jde jde  6 Oct  8 14:02 notes.txt
-r-------- 1 jde jde 13 Oct  8 14:05 renamed.txt
```

Renaming a file does not change the file itself: it changes the **directory** that lists its name. What counts is the `w` permission on the directory, and `~/permissions` is your directory, which you can write to. Deleting a file works the same way.

### ❗ Take away the directory’s write permission[](#take-away-the-directorys-write-permission)

Find and execute the appropriate `chmod` command to remove the write permission of the owner from the `~/permissions` directory itself.

🔑Solution

``` lumis
$> chmod u-w ~/permissions
```

Try to rename the file back, then to create a new file:

``` lumis
$> mv renamed.txt locked.txt
$> touch new.txt
```

Will either command work? You own both the directory and the file.

🤔Check your prediction

``` lumis
mv: cannot move 'renamed.txt' to 'locked.txt': Permission denied
touch: cannot touch 'new.txt': Permission denied
```

Without `w` on the directory, you can no longer add, rename or remove anything in it, even files that you own and could write to.

Give the directory its write permission back.

🔑Solution

``` lumis
$> chmod u+w ~/permissions
```

### ❗ Go through a directory you cannot list[](#go-through-a-directory-you-cannot-list)

Create a directory with a file in it, then leave the directory only the `x` permission, for its owner only:

``` lumis
$> mkdir closed
$> echo "You found me" > closed/secret.txt
$> chmod 100 closed
```

Try to list the directory, then to read the file inside it:

``` lumis
$> ls closed
$> cat closed/secret.txt
```

Which of the two commands will work?

🤔Check your prediction

``` lumis
ls: cannot open directory 'closed': Permission denied
You found me
```

The `r` permission of a directory lets you see the names of the files in it. The `x` permission lets you go through it to reach a file whose name you already know. `secret.txt` is readable by you, so `cat` works.

## ❗ Execute a script[](#execute-a-script)

Create a small shell script and run it:

``` lumis
$> echo 'echo "Hello from a script"' > hello.sh
$> ./hello.sh
```

Will it run?

🤔Check your prediction

``` lumis
-bash: ./hello.sh: Permission denied
```

New files are not executable: the server gave `hello.sh` the permissions `rw-rw-r--`, like `notes.txt`.

Find and execute the appropriate `chmod` command to make the script executable by its owner only, until you can run it successfully.

🔑Solution

``` lumis
$> chmod u+x hello.sh
$> ./hello.sh
Hello from a script
$> ls -l hello.sh
-rwxrw-r-- 1 jde jde 27 Oct  8 14:10 hello.sh
```

`rwxrw-r--` is `764`.

## ❗ Where you are “other”[](#where-you-are-other)

So far, you have only worked with your own files. Most files on this server belong to other users, and for them, you are “other”.

### ❗ Your classmates’ home directories[](#your-classmates-home-directories)

Look at the permissions of the home directories on the server, your own among them:

``` lumis
$> ls -l /home
```

Pick a classmate’s username in the list, and try to go into their home directory:

``` lumis
$> cd /home/<username>
```

Will it work?

🤔Check your prediction

``` lumis
-bash: cd: /home/bob: Permission denied
```

Every home directory is `drwxr-x---` (`750`), owned by its user and by that user’s own group. You are neither that user nor in their group, so you are “other”, and others have no permissions at all.

### ❗ Who can read the passwords?[](#who-can-read-the-passwords)

Look at the permissions of the two files that hold the accounts of the server:

``` lumis
$> ls -l /etc/passwd /etc/shadow
-rw-r--r-- 1 root root   3466 Sep 23 17:15 /etc/passwd
-rw-r----- 1 root shadow 7610 Sep 23 17:15 /etc/shadow
```

Which of them can you read? Try to display the first lines of each:

``` lumis
$> head -n 3 /etc/passwd
$> head -n 3 /etc/shadow
```

🤔Check your prediction

``` lumis
$> head -n 3 /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin

$> head -n 3 /etc/shadow
head: cannot open '/etc/shadow' for reading: Permission denied
```

Everyone can read `/etc/passwd` (`644`), which many programs need to translate user names into UIDs and vice versa. The password hashes are in `/etc/shadow` instead, which only `root` can write and only the `shadow` group can read (`640`).

## ❗ Decide what others can read[](#decide-what-others-can-read)

🛠️

Find a classmate for this part. You will each create a file, and check whether the other can read it.

Create a file in `/tmp`, the server’s directory for temporary files, which everyone can write to. Start its name with **your username**, since everyone can see the names of the files in `/tmp`:

``` lumis
$> echo "Hi from jde" > /tmp/jde-note.txt
$> ls -l /tmp/jde-note.txt
-rw-rw-r-- 1 jde jde 12 Oct  8 14:20 /tmp/jde-note.txt
```

Ask your classmate to read your file:

``` lumis
$> cat /tmp/jde-note.txt
```

Will it work?

🤔Check your prediction

It works: your classmate is “other” for your file, and others can read it (`r--`).

Find and execute the appropriate `chmod` command to remove the read permission of others from your file.

🔑Solution

``` lumis
$> chmod o-r /tmp/jde-note.txt
```

Ask your classmate to read your file again. Will it work this time?

🤔Check your prediction

``` lumis
cat: /tmp/jde-note.txt: Permission denied
```

Your classmate is still “other”, and others no longer have any permission on your file (`---`).

When you are done, delete your file:

``` lumis
$> rm /tmp/jde-note.txt
```

## 🏁 What have I done?[](#what-have-i-done)

You controlled who can do what with your files on a server shared by the whole class. Your classmates were not hypothetical “other users”: they were logged in next to you, and some of your commands decided what they could see.

Along the way, you:

- Removed your own permissions on a file, and set them back.
- Renamed a file you could not write, and then could not, once its directory was protected.
- Read a file in a directory you could not list.
- Made a script executable.
- Found that you could not enter your classmates’ home directories, or read the password hashes of the server.
- Shared a file with a classmate, then took it back.

Every file has an owner and a group, and three permissions, read, write and execute, for each of three categories of users: the owner, the group and others. Unix checks only one category, the first that applies to you. That is why removing your own read permission locked you out of your own file, even though your group could still read it.

Owning a file does not exempt you from its permissions, but it lets you change them. Only the owner of a file, or `root`, can change its permissions with `chmod`.

The permissions of a directory are about the names it holds, not about the files themselves. `r` lets you list the names, `w` lets you add, rename and remove them, and `x` lets you go through the directory to a file whose name you know. That is why renaming `locked.txt` only depended on your directory, and why a directory with `x` alone still let you read `secret.txt`.

Being “other” is the ordinary situation on a shared machine. The other users’ home directories are closed to you. When you removed the read permission of others from your note, your classmate lost access to it without you having to know who they were.

Later in this course, you will run applications on your own server. Deciding which user an application runs as, and what that user may read and write, is how you limit the damage when something goes wrong.

## 💥 Troubleshooting[](#troubleshooting)

Here’s a few tips about some problems you may encounter during this exercise.

### 💥 `Permission denied` when I go back into a directory[](#permission-denied-when-i-go-back-into-a-directory)

You probably removed the `x` permission of a directory you own. Give it back, for example from your home directory:

``` lumis
$> cd ~
$> chmod u+x ~/permissions/closed
```

### 💥 I cannot create or rename anything in `~/permissions`[](#i-cannot-create-or-rename-anything-in-permissions)

You probably removed the `w` permission of the directory and did not give it back:

``` lumis
$> chmod u+w ~/permissions
```

[Back to top](#top)
