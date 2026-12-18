# Command Line

Learn what a command line interface is and learn the basics of navigating and manipulating your filesystem in a Unix shell.

On this page Table of contents

- [Presentation](#presentation)
- [Back to the command line](#back-to-the-command-line)
  - [What is a Command Line Interface (CLI)?](#what-is-a-command-line-interface-cli)
  - [Why use it?](#why-use-it)
  - [Open a CLI](#open-a-cli)
  - [Install WSL (Windows only)](#install-wsl-windows-only)
  - [Windows users: drives and copy/paste](#windows-users-drives-and-copypaste)
- [How to use the CLI](#how-to-use-the-cli)
  - [Work in progress…](#work-in-progress)
  - [Writing commands](#writing-commands)
  - [Options vs. values](#options-vs-values)
    - [Options with values](#options-with-values)
  - [Naming things when using CLI](#naming-things-when-using-cli)
  - [Auto-completion](#auto-completion)
  - [Getting help](#getting-help)
    - [Interactive help pages](#interactive-help-pages)
    - [Unix Command Syntax](#unix-command-syntax)
- [Using the filesystem](#using-the-filesystem)
  - [The `pwd` command](#the-pwd-command)
  - [The `ls` command](#the-ls-command)
  - [The `cd` command](#the-cd-command)
    - [Absolute paths](#absolute-paths)
    - [The `.` path](#the--path)
    - [The `..` path](#the--path-1)
    - [Path reference](#path-reference)
    - [Your projects directory](#your-projects-directory)
  - [The `mkdir` command](#the-mkdir-command)
  - [The `touch` command](#the-touch-command)
  - [The `echo` command](#the-echo-command)
  - [The `cat` command](#the-cat-command)
  - [Stopping running commands](#stopping-running-commands)
- [Nano](#nano)
  - [Editing a file without a window](#editing-a-file-without-a-window)
  - [Editing files with nano](#editing-files-with-nano)
    - [Saving files](#saving-files)
    - [Confirming the filename](#confirming-the-filename)
  - [Setting nano as the default editor](#setting-nano-as-the-default-editor)
- [Vim](#vim)
  - [Help, Vim opened and I can’t get out](#help-vim-opened-and-i-cant-get-out)
  - [Should you learn it?](#should-you-learn-it)
- [The `PATH` variable](#the-path-variable)
  - [Understanding the `PATH`](#understanding-the-path)
  - [Finding commands](#finding-commands)
  - [Using non-system commands](#using-non-system-commands)
    - [Custom command example](#custom-command-example)
    - [Executing a command in a directory that’s not in the `PATH`](#executing-a-command-in-a-directory-thats-not-in-the-path)
  - [Updating the `PATH` variable](#updating-the-path-variable)
    - [Does it work?](#does-it-work)
    - [What have I done?](#what-have-i-done)
- [Appendix: unleash your terminal](#appendix-unleash-your-terminal)
  - [Oh My Zsh](#oh-my-zsh)
  - [Other tools for the command line lover](#other-tools-for-the-command-line-lover)
- [Appendix: Vim](#appendix-vim)
  - [How Vim works](#how-vim-works)
  - [Normal mode](#normal-mode)
  - [Insert mode](#insert-mode)
  - [Back in normal mode: moving and editing](#back-in-normal-mode-moving-and-editing)
    - [Moving without the arrow keys](#moving-without-the-arrow-keys)
  - [Command mode](#command-mode)
  - [Trying it yourself](#trying-it-yourself)
  - [Learning more](#learning-more)
- [Appendix: installing the WSL step by step](#appendix-installing-the-wsl-step-by-step)
  - [Do you already have it?](#do-you-already-have-it)
  - [Install the WSL itself](#install-the-wsl-itself)
  - [Install Ubuntu](#install-ubuntu)
  - [Open the WSL again later](#open-the-wsl-again-later)
  - [If it says virtualization is not enabled](#if-it-says-virtualization-is-not-enabled)

## Presentation

[](/2026/course/101-command-line/slides/?show-notes=true) [](/2026/course/101-command-line/slides/)

## Back to the command line[](#back-to-the-command-line)

[Command line interfaces](https://en.wikipedia.org/wiki/Command-line_interface) are still in wide use today.

### What is a Command Line Interface (CLI)?[](#what-is-a-command-line-interface-cli)

A CLI is a tool that allows you to use your computer by **writing** what you want to do (i.e. **commands**), instead of clicking on things.

It’s been installed on computers for a long time, but it has evolved [“a little”](https://github.com/readme/featured/future-of-the-command-line) since then. It usually looks something like this:

![CLI](images/cli-6ed6f0795d1128baf09640536dbc7d35.jpg)

### Why use it?[](#why-use-it)

A CLI is not very user-friendly or visually appealing but it has several advantages:

- It requires very **few resources** (e.g. memory), which is convenient where resources are scarce (e.g. embedded systems, web servers).
- It can be easily **automated** through scripting.
- It is ultimately **more powerful and efficient** than any GUI for many computing tasks.

For these reasons, a lot of tools, **especially development tools**, don’t have any GUI and are only usable through a CLI. Or they have a limited GUI that does not have as many options as the CLI.

**Thus, using a CLI is a requirement for any developer today.**

### Open a CLI[](#open-a-cli)

**CLIs are available on every operating system.**

On **Unix-like** systems *(like macOS or Linux)*, it’s an application called the **Terminal**.

You can use it right away, as it’s the *de-facto* standard.

On **Windows**, the default CLI is called **cmd** (or **Invite de commandes** in French) However, it does not use the same syntax as Unix-like CLIs *(plus, it’s bad)*.

You also have [PowerShell](https://en.wikipedia.org/wiki/PowerShell) which is better, but is not a Unix-like CLI either.

**You’ll need to install an alternative.**

📚More information

Software terminals are an emulation of old physical terminals like [TTYs](https://en.wikipedia.org/wiki/Teleprinter) or the [VT100](https://en.wikipedia.org/wiki/VT100). You will still find references to the term “TTY” in the documentation of some modern command line tools.

### Install WSL (Windows only)[](#install-wsl-windows-only)

You’re going to install the [**Windows Subsystem for Linux (WSL)**](https://learn.microsoft.com/en-us/windows/wsl/about), a tool that allows you to run a Linux environment on your Windows machine, without using a virtual machine or setting up a dual boot.

![WSL](images/wsl-ubuntu-1b8529312470f0a8396621a602cf809e.jpg)

The default Linux distribution installed will be Ubuntu, which is perfect for the purposes of this course. The installation will ask you for a **username** and a **password**. We suggest you use the same username as for the rest of the course, and that you use the same password as your Windows user account’s.

Two pages describe the installation:

- [The appendix at the end of this page](#appendix-installing-the-wsl-step-by-step) walks through it with screenshots of each command and its output, shows how to open your Linux system again once it is installed, and covers the machine where the installation stops because virtualization is not enabled.
- [The official installation instructions](https://learn.microsoft.com/en-us/windows/wsl/install) are Microsoft’s own reference.

### Windows users: drives and copy/paste[](#windows-users-drives-and-copypaste)

This is how you reference or use your **drives** (`C:`, `D:`, etc) in the Windows Subsystem for Linux (WSL):

``` lumis
$> cd /mnt/c/foo/bar
$> cd /mnt/d/foo
```

**Copy/Paste**

In a terminal, `Ctrl-C` already means something else: it **stops the command that is running** (see [stopping running commands](#stopping-running-commands)). It therefore **can’t** be used as a shortcut to copy things from the CLI. Instead, the terminal window that the **W**indows **S**ubsystem for **L**inux (WSL) runs in has two shortcuts of its own:

- `Ctrl-Shift-C` to **copy** things from the CLI
- `Ctrl-Shift-V` to **paste** things to the CLI

## How to use the CLI[](#how-to-use-the-cli)

When you open the CLI you will find a blank screen that looks like this:

``` lumis
$>
```

These symbols represent **the prompt** and are used to indicate that you have the lead. **The computer is waiting for you to type something** for it to execute.

Note

The prompt is not always `$>`.

For example, on earlier macOS versions, it used to be `bash3.2$`, indicating the name of the shell ([Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell))) and its version.

On more recent macOS versions using [the Z shell (Zsh)](https://en.wikipedia.org/wiki/Z_shell), the prompt might indicate your username, your computer’s name and the current directory, e.g. `jde@MyComputer ~ %`.

![](images/bash-prompt-67b697cea03a8c034de05602513bb043.png)

![](images/zsh-prompt-5b82ed5f0c93229e015473cd2b8ab884.png)

**For consistency, we will always use `$>` to represent the prompt.**

### Work in progress…[](#work-in-progress)

When the computer is working, the prompt disappears and you no longer have control.

![Sleep](images/sleep-45db509c448d9163a31754a1298d7d43.png)

When the computer is done working, it will indicate that you are back in control by showing the prompt again.

![Sleep done](images/sleep-done-da07c31d8690ce1a51aae9336483c345.png)

Note

The `sleep` command tells the computer to do nothing for the specified number of seconds.

### Writing commands[](#writing-commands)

A command is a **word** that you have to type in the CLI that will **tell the computer what to do**.

The syntax for using commands looks like this:

``` lumis
$> name arg1 arg2 arg3 ...
```

Note the use of **spaces** to separate the different **arguments** of a command.

- `name` represents the **command** you want to execute.
- `arg1 arg2 arg3 ...` represent the **arguments of the command**, each of them **separated by a space**.

### Options vs. values[](#options-vs-values)

There are two types of arguments to use with a command (if needed):

**Options** usually specify **how** the command will behave. By convention, they are preceded by `-` or `--`:

``` lumis
$> ls -a -l
```

We use the `ls` command to **l**i**s**t the content of the current directory. The options tell `ls` **how** it should do so:

- `-a` tells it to print **a**ll elements (including hidden ones).
- `-l` tells it to print elements in a **l**ist format, rather than on one line.

**Values** not preceded by anything usually specify **what** will be used by the command:

``` lumis
$> cd /Users/Batman
```

Here, we use the `cd` command to move to another directory (or **c**hange **d**irectory).

And the argument `/Users/Batman` tells the command **what** directory we want to move to.

#### Options with values[](#options-with-values)

**Values** can also be linked to an option:

``` lumis
$> head -n 5 notes.txt
```

The `head` command prints the beginning of a file. In this example, it takes **one option**:

- `-n` tells it how many li**n**es to print; it is followed **immediately** by `5`, which is the **value** of that option.

It then takes **one value**:

- `notes.txt` is the file to print the beginning of.

There are two values in this example: one linked to the `-n` option, and one used by the overall command.

### Naming things when using CLI[](#naming-things-when-using-cli)

You should avoid the following characters in directories and file names you want to manipulate with the CLI:

- **spaces** *(they’re used to separate arguments in command)*.
- **accents** (e.g. `é`, `à`, `ç`, etc).

They can cause **errors** in some scripts or tools, and will inevitably complicate using the CLI. If you have a `Why So Serious` directory, this **WILL NOT work**:

``` lumis
$> ls Why So Serious
```

This command will be interpreted as a call to the `ls` command with **three arguments**: `Why`, `So` and `Serious`.

You **can** use arguments containing spaces, but you have to **escape** them first, either with **quotation marks** or **backslashes**:

``` lumis
$> ls "Why So Serious"
```

``` lumis
$> ls Why\ So\ Serious
```

### Auto-completion[](#auto-completion)

It’s not fun to type directory names, especially when they have spaces you must escape in them, so the CLI has **auto-completion**. Type the first few characters of the file or directory you need, then hit the `Tab` key:

![](images/auto-complete-ac30bdedb4c1c7032c1f20da32f51570.png)

- Tab -\> v Tab v

![](images/auto-complete-tab-a0eaeeaad704df7855ec49fa11d6f1e9.png)

If there are multiple files or directories that begin with the **same characters**, pressing `Tab` will not display anything. You need hit `Tab` **a second time** to display the list of available choices:

![Multiple Files Autocompletion](images/auto-complete-multiple-565b8af39d5e699ef46c5d39be5069d0.png)

You can type just enough characters so that the CLI can determine which one you want (in this case `c` or `w`), then hit `Tab` again to get the full path.

### Getting help[](#getting-help)

You can get help on most advanced commands by executing them with the `--help` option. As the option’s name implies, it’s designed to **give you some help** on how to use the command:

![Tar Command Help](images/tar-help-b2921c1d3db943a4fb9e48c438cb2314.png)

Some commands don’t have the `--help` option, but there are alternative sources of information depending on what operating system you’re on:

- On Linux (including the WSL) or macOS, use `man ls` to display the **manual** for the `ls` command.
- There is also [tldr pages](https://tldr.sh): simplified, community-driven manual pages that show the most common uses of a command instead of all its options. Install a client with `brew install tlrc` on macOS, or with `sudo apt install tldr` in the WSL or on Ubuntu.

#### Interactive help pages[](#interactive-help-pages)

Some help pages or commands will take over the screen to display their content, hiding the prompt and previous interactions.

Usually, it means that there is content that takes more than one screen to be shown. You can “scroll” up and down line-by-line using the arrow keys or the `Enter` key.

To quit these interactive documentations, use the `q` (**q**uit) key.

![Interactive Help](images/interactive-help-152db2c40aa2d4305fb4504103fb3c1e.png)

#### Unix Command Syntax[](#unix-command-syntax)

When reading a command’s manual or documentation, you may find some strange syntax that make little sense to you, like:

``` lumis
cd [-L|[-P [-e]] [-@]] [dir]
ls [-ABCFGHLOPRSTUW@abcdefghiklmnopqrstuwx1] [file ...]
```

Here are some explanations:

- `[]`: Whatever’s inside is **optional** (ex: `[-e]`).
- `|`: You have to **choose between** options (ex: `-L|-P`).
- `...`: Whatever’s before can be **repeated** (ex: `[file ...]`).

Depending on the documentation, you will also see symbols like this:

- `<value>`
- `--option=VALUE`

**DON’T WRITE `<value>` or `VALUE`**. Replace it by an appropriate value for that option or argument.

## Using the filesystem[](#using-the-filesystem)

### The `pwd` command[](#the-pwd-command)

When you open a CLI, it places you in your **home directory**. From there you can navigate your filesystem to go to other directories *(more on that later)*.

But first, you might want to check **where** you currently are. Use the `pwd` command:

``` lumis
$> pwd
/Users/Batman
```

Note

`pwd` means “**p**rint **w**orking **d**irectory”: it gives you the absolute path to the directory you’re currently in.

### The `ls` command[](#the-ls-command)

Now that you know where you are, you might want to know **what your current directory is containing**.

Use the `ls` command:

``` lumis
$> ls
(lots and lots of files)
```

Note

`ls` means “**l**i**s**t”: it lists the contents of a directory.

By default, `ls` doesn’t list **hidden elements**. By convention in Unix-like systems, files that start with `.` (a dot) are hidden.

If you want it to do that, you need to pass the `-a` (**a**ll) option:

``` lumis
$> ls -a
(lots and lots of files, including the hidden ones)
```

### The `cd` command[](#the-cd-command)

It’s time to go out a little and move to another directory.

Suppose you have a `Documents` directory in your home directory, that contains another directory `TopSecret` where you want to go. Use the `cd` (**c**hange **d**irectory) command, passing it as argument **the path to the directory** you want to go to:

``` lumis
$> pwd
/Users/Batman

$> cd Documents/TopSecret

$> pwd
/Users/Batman/Documents/TopSecret
```

This is a **relative path**: it is relative to the current working directory.

#### Absolute paths[](#absolute-paths)

You can also go to a specific directory anywhere on your filesystem like this:

``` lumis
$> cd /Users/Batman/Documents

$> pwd
/Users/Batman/Documents
```

This is an **absolute path** because it starts with a `/` character. It starts at the root of your filesystem so it does not matter where you are now.

💎Tip

You also have **auto-completion** with the `cd` command. Hit the `Tab` key after entering some letters.

#### The `.` path[](#the--path)

The `.` path represents the current directory. The following commands are strictly equivalent:

``` lumis
$> cd Documents/TopSecret
```

``` lumis
$> cd ./Documents/TopSecret
```

You can also *not go anywhere*:

``` lumis
$> pwd
/Users/Batman

$> cd .

$> pwd
/Users/Batman
```

Or make a compressed archive of the current directory with the [`tar` (**t**ape **ar**chive)](https://en.wikipedia.org/wiki/Tar_(computing)) command:

``` lumis
$> tar -c -z -v -f /somewhere/archive.tar.gz .
```

This does not seem very useful now, but it will be in further tutorials.

#### The `..` path[](#the--path-1)

To go up into the parent directory, use the `..` path (**don’t forget the space between `cd` and `..`**):

``` lumis
$> pwd
/Users/Batman/Documents

$> cd ..

$> pwd
/Users/Batman
```

On **macOS**, you can also drag and drop a directory from the Finder to the CLI to see its absolute path automatically written:

``` lumis
$> cd
(Drag and drop a directory from the Finder, and...)
$> cd /Users/Batman/Pictures/
```

This does not work in the WSL: dropping a directory from the Explorer writes a Windows path such as `C:\Users\jde\Pictures`, which your Linux shell does not understand. Write the path yourself in the `/mnt/c/...` form instead.

At any time and from anywhere, you can return to your **home directory** with the `cd` command, without any argument or with a `~` (tilde):

``` lumis
$> cd
$> pwd
/Users/Batman
```

``` lumis
$> cd ~
$> pwd
/Users/Batman
```

💎Tip

To type the `~` character, use this combination:

- `AltGr-^` on **Windows**
- `Alt-N` on **Mac**

These are **dead keys**: nothing appears on screen until you press the space bar afterwards.

#### Path reference[](#path-reference)

| Path        | Where                                                                                                             |
|:------------|:------------------------------------------------------------------------------------------------------------------|
| `.`         | The current directory.                                                                                            |
| `..`        | The parent directory.                                                                                             |
| `foo/bar`   | The file/directory `bar` inside the directory `foo` in the current directory. This is a **relative path**.        |
| `./foo/bar` | *Same as the above*                                                                                               |
| `/foo/bar`  | The file/directory `bar` inside the directory `foo` at the root of your filesystem. This is an **absolute path**. |
| `~`         | Your home directory. This is an **absolute path**.                                                                |
| `~/foo/bar` | The file/directory `bar` inside the directory `foo` in your home directory. This is an **absolute path**.         |

#### Your projects directory[](#your-projects-directory)

Throughout this course, you will often see the following command (*or something resembling it*):

``` lumis
$> cd /path/to/projects
```

This means that you use **the path to the directory in which you store your projects**. For example, on John Doe’s macOS system, it could be `/Users/jde/Projects`.

Warning

Do not actually write `/path/to/projects`. It will obviously fail, unless you happen to have a `path` directory that contains a `to` directory that contains a `projects` directory…

**Windows users:** if your username contains **spaces** or **accents**, you should **NOT** store your projects under your home directory. You should find a path elsewhere on your filesystem. This will save you **a lot of needless pain and suffering**.

### The `mkdir` command[](#the-mkdir-command)

You can create directories with the CLI.

Use the `mkdir` (**m**a**k**e **dir**ectory) command to create a new directory in the current directory:

``` lumis
$> mkdir BatmobileSchematics
$> ls
BatmobileSchematics
```

You can also create a directory elsewhere:

``` lumis
$> mkdir ~/Documents/TopSecret/BatmobileSchematics
```

This will only work if all directories down to `TopSecret` already exist. To automatically create all intermediate directories, add the `-p` (**p**arents) option:

``` lumis
$> mkdir -p ~/Documents/TopSecret/BatmobileSchematics
```

### The `touch` command[](#the-touch-command)

The `touch` command updates the last modification date of a file. It also has the useful property of creating the file if it doesn’t exist.

Hence, it’s a **quick way to create an empty file** in the CLI:

``` lumis
$> touch foo.txt

$> ls
foo.txt
```

### The `echo` command[](#the-echo-command)

The `echo` command simply **echo**es its arguments back to you:

``` lumis
$> echo Hello World
Hello World
```

This seems useless, but can be quite powerful when combined with Unix features like [redirection](https://en.wikipedia.org/wiki/Redirection_(computing)). For example, you can **redirect the output to a file**.

The `>` operator means *”**write** the output of the previous command into a file”*. This allows you to quickly create a simple text file:

``` lumis
$> echo foo > bar.txt

$> ls
bar.txt
```

If the file already exists, it is overwritten. You can also use the `>>` operator, which means *”**append** the output of the previous command to the end of a file”*:

``` lumis
$> echo bar >> bar.txt
```

### The `cat` command[](#the-cat-command)

The `cat` command can display one file or con**cat**enate multiple files in the CLI. For example, this displays the contents of the previous example’s file:

``` lumis
$> cat bar.txt
foo
bar
```

This creates a new `hello.txt` file and displays the result of concatenating the two files:

``` lumis
$> echo World > hello.txt

$> cat bar.txt hello.txt
foo
bar
World
```

### Stopping running commands[](#stopping-running-commands)

Sometimes a command will take too long to execute.

As an example, run this command which will wait one hour before exiting:

``` lumis
$> sleep 3600
```

As you can see, the command keeps executing and you **no longer have a prompt**. Anything you type is ignored, as it is no longer interpreted by the shell, but by the `sleep` command instead (which doesn’t do anything with it).

By convention in Unix shells, you can always terminate a running command by typing `Ctrl-C` (press the **C** key while holding the **C**on**tr**o**l** key).

Warning

Note that `Ctrl-C` **forces termination** of a running command. It might not have finished what it was doing.

## Nano[](#nano)

![](images/nano-931874628c2fd20c9bb50c34c82b404e.jpg)

> Nano: a simple CLI editor to keep your sanity.

### Editing a file without a window[](#editing-a-file-without-a-window)

Sooner or later you will have to edit a file on a machine that has no graphical interface, like the server you will be given later in this course. You then need an editor that runs in the terminal.

[Nano](https://en.wikipedia.org/wiki/GNU_nano) is one, it is simple to use, and it is installed on most Unix-like systems (including the WSL). It is the one we suggest you use.

Open a file by running the `nano` command with the path to the file you want to create or edit:

``` lumis
$> nano test.txt
```

### Editing files with nano[](#editing-files-with-nano)

Editing files is much more straightforward and intuitive with nano. Once the file is open, you can simply type your text and move around with arrow keys:

![Nano](images/nano-7b9102d73cdd72c1e0cdc826607543fe.png)

💎Tip

Nano also helpfully prints its main keyboard shortcuts at the bottom of the window. The most important one is `^X` for Exit. In keyboard shortcut parlance, the `^` symbol always represents the control key.

So, **to exit from nano, type `Ctrl-X`**.

#### Saving files[](#saving-files)

When you exit nano with `Ctrl-X`, it will ask you whether you want to save your changes:

![Nano Save](images/nano-save-037da32262fbc35f70e75ebaaaf41778.png)

Press the `y` key to save or the `n` key to discard your changes.

#### Confirming the filename[](#confirming-the-filename)

When saving changes, nano will always ask you to **confirm the filename** where the changes should be saved:

![Nano Filename](images/nano-filename-209a588010095db32640dbff746001bd.png)

As you can see, it tells you the name of the file you opened. Now you can:

- Simply press `Enter` to save the file.
- Or, change the name to save your changes to another file (and keep the unmodified original).

### Setting nano as the default editor[](#setting-nano-as-the-default-editor)

Editing the shell configuration will depend on your shell: for Zsh (the default terminal shell on macOS) or Bash shell (the default in the WSL and most Linux systems), you have to set the `$EDITOR` environment variable. You can do that by adding the line `export EDITOR=nano` to your **`~/.zshrc` or `~/.bashrc` file** depending on which shell you are using. Run the command for your shell to add it at the end of the file:

``` lumis
$> echo 'export EDITOR=nano' >> ~/.bashrc  # on WSL or Linux
$> echo 'export EDITOR=nano' >> ~/.zshrc   # on macOS
```

Remember that you must **relaunch your terminal** for this change to take effect.

If you are unsure of what shell you are using, type in the following command. The output will display the name of your current shell.

``` lumis
$> echo $0
bash
```

💎Tip

Now that you know how to use nano, you can also edit your Bash profile file with the following command: `nano ~/.bashrc`.

Note

On Ubuntu, you can list available editors and choose the default one with the following command:

``` lumis
$> sudo update-alternatives --config editor
```

## Vim[](#vim)

[**Vim**](https://en.wikipedia.org/wiki/Vim_(text_editor)) is an infamous CLI editor originally developed in 1991 for the Unix operating system.

Note

The name comes from “**vi** i**m**proved”, because Vim is an improved clone of an earlier editor: [vi](https://en.wikipedia.org/wiki/Vi_(text_editor)) (from “**vi**sual”), developed in 1976.

### Help, Vim opened and I can’t get out[](#help-vim-opened-and-i-cant-get-out)

**Some developer tools open Vim for you**, without asking. Git, for example, opens an editor when you describe a change, and on many systems that editor is Vim. You find yourself in a full-screen editor where what you type does nothing, or something you did not ask for, and where none of the usual ways out work.

![Vim opened by git commit](images/vim-git-message-82542bf3119fa6aa4cae171e16ec08c3.png)

If this happens (*and it will*), there’s **one** imperative rule to follow:

**DO NOT PANIC!**

To leave Vim without saving anything, type this, in this order:

1.  The `Esc` key.
2.  `:q!` — a colon, the letter `q`, then an exclamation mark.
3.  The `Enter` key.

You are back at your prompt, and the file is unchanged.

💎Tip

To avoid meeting Vim by accident in the first place, tell your tools to use nano instead: see [setting nano as the default editor](#setting-nano-as-the-default-editor).

### Should you learn it?[](#should-you-learn-it)

Knowing how to escape Vim is enough for this course: nano is the editor we suggest you use, and every exercise that asks you to edit a file on a server works with it.

Vim is worth more than that, though, if you want to be at home on the command line. Sometimes it’s just the **only editor you have** (e.g. on a server). It is also much more powerful than nano and will let you edit text at the speed of light once you know your way around it. Some developers use nothing else.

If that tempts you, [the appendix on Vim](#appendix-vim) at the end of this page explains how it works, walks you through one complete edit, and points you at a tutorial.

## The `PATH` variable[](#the-path-variable)

When you type a command in the CLI, it will try to see **if it knows this command** by looking in some directories to see if there is an **executable file that matches the command name**.

``` lumis
$> rubbish
bash: rubbish: command not found
```

This means that the CLI failed to find the executable named `rubbish` in any of the directories where it looked.

The list of the directories (and their paths) in which the CLI searches is stored in the `PATH` environment variable, each of them being separated with a `:`.

You can print the content of your `PATH` variable to see this list:

``` lumis
$> echo $PATH
/usr/local/bin:/bin:/usr/bin:/custom/dir
```

### Understanding the `PATH`[](#understanding-the-path)

Assuming your `PATH` looks like this:

``` lumis
$> echo $PATH
/usr/local/bin:/bin:/usr/bin:/custom/dir
```

What happens when you run the following command?

``` lumis
$> ls -a -l
```

1.  The shell will look in the `/usr/local/bin` directory. *There is no executable named `ls` there, moving on…*
2.  The shell will look in the `/bin` directory. **There is an executable named `ls` there!** Execute it with arguments `-a` and `-l`.
3.  We’re done here. No need to look at the rest of the `PATH`. If there happens to be an `ls` executable in the `/custom/dir` directory, it will **not be used**.

### Finding commands[](#finding-commands)

You can check where a command is with the `which` command:

``` lumis
$> which ls
/bin/ls
```

If there are multiple versions of a command in your `PATH`, you can add the `-a` option to list them **a**ll:

``` lumis
$> which -a git
/opt/homebrew/bin/git
/usr/bin/git
```

Note

Remember, the shell will use the first one it finds, so in this example it would use `/opt/homebrew/bin/git` if you type `git`, completely ignoring `/usr/bin/git`.

### Using non-system commands[](#using-non-system-commands)

Many development tools you install come with executables that you can run from the CLI (e.g. Git, Node.js, MongoDB).

Some of these tools will install their executable in a **standard directory** like `/usr/local/bin`, which is already in your `PATH`. Once you’ve installed them, you can simply run their new commands. Git and Node.js, for example, do this.

However, sometimes you’re downloading only an executable and saving it in a directory somewhere that is **not in the `PATH`**.

#### Custom command example[](#custom-command-example)

Run the following commands to write a simple Hello World shell script and make it into an executable:

``` lumis
$> mkdir -p ~/hello-program/bin
$> printf '#!/bin/sh\necho Hello World\n' > ~/hello-program/bin/hello
$> chmod +x ~/hello-program/bin/hello
```

📚

The `printf` command prints its argument, here interpreting `\n` as a line break, and the `>` operator writes that output into the file (as seen in [the `echo` command](#the-echo-command)). The file you have just created contains these two lines:

``` lumis
#!/bin/sh
echo Hello World
```

The first line tells the system which program should run the script. The second line is the script itself.

A new file is not executable, so the `chmod` (**ch**ange **mod**e) command is used to add (`+`) the permission to e**x**ecute it.

Would you like to know more?

🚀 Cool!

📚 Always tell me more!

😵‍💫 Stop telling me more...

You should now be able to find it in the `~/hello-program/bin` directory:

``` lumis
$> ls ~/hello-program/bin
hello
```

It’s now installed, we can find it using the CLI, but it still cannot be run. Why?

``` lumis
$> hello
command not found: hello
```

#### Executing a command in a directory that’s not in the `PATH`[](#executing-a-command-in-a-directory-thats-not-in-the-path)

You can run a command from anywhere by writing **the absolute path to the executable**:

``` lumis
$> ~/hello-program/bin/hello
Hello World
```

You can also **manually go to the directory** containing the executable and **run the command there**:

``` lumis
$> cd ~/hello-program/bin
$> ./hello
Hello World
```

💎Tip

When the first word on the CLI starts with `/`, `~/`, `./` or `../`, the shell interprets it as a file path. Instead of looking for a command in the `PATH`, it simply executes that file.

But, ideally, you want to be able to **just type `hello`**, and have the script be executed. For this, you need to **add the directory containing the executable** to your `PATH` variable.

### Updating the `PATH` variable[](#updating-the-path-variable)

To add a new path in your `PATH` variable, you have to edit a special file, used by your CLI interpreter (shell). This file depends upon the shell you are using:

| CLI                                           | File to edit |
|:----------------------------------------------|:-------------|
| WSL / Bash                                    | `~/.bashrc`  |
| Terminal / [Zsh](http://zsh.sourceforge.net/) | `~/.zshrc`   |

Open the adequate file (`.bashrc` for this example) from the CLI with `nano` or your favorite editor if it can display hidden files:

``` lumis
$> nano ~/.bashrc
```

Add this line at the bottom of your file (use `i` to enter **insert** mode if using Vim):

``` lumis
export PATH="$HOME/hello-program/bin:$PATH"
```

If you’re in nano, press `Ctrl-X`, then answer `Yes` and confirm the filename. If you’re in Vim, press `Esc` when you’re done typing, then `:wq` and `Enter` to save and quit.

#### Does it work?[](#does-it-work)

Warning

Remember to **close and re-open your CLI** to have the shell reload its configuration file.

You should now be able to run the Hello World shell script as a command simply by typing `hello`:

You don’t even have to be in the correct directory:

``` lumis
$> hello
Hello World
```

``` lumis
$> cd
$> pwd
/Users/jde
$> hello
Hello World
```

And your CLI knows where it is:

``` lumis
$> which hello
/Users/jde/hello-program/bin/hello
```

It knows this because the directory containing the script is now in your PATH:

``` lumis
$> echo $PATH
/Users/jde/hello-program/bin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin
```

#### What have I done?[](#what-have-i-done)

You have **added a directory to the `PATH`**:

``` lumis
export PATH="$HOME/hello-program/bin:$PATH"
```

This line says:

- Modify the `PATH` variable.
- In it, put the new directory `$HOME/hello-program/bin` and the previous value of the `PATH`, separated by `:`.

The next time you run a command, your shell will **first look** in this directory for executables, then in the **rest of the `PATH`**.

**Common mistakes**

- What you must put in the `PATH` is **NOT** the path to the executable, but the path to the **directory containing the executable**.
- You must re-open your CLI for the change to take effect: the shell configuration file (e.g. `~/.bashrc`) is only applied when the shell starts.

## Appendix: unleash your terminal[](#appendix-unleash-your-terminal)

![](images/unleash-your-terminal-2529d0e7a3738449255d0c415f2bbdd3.png)

This appendix is a collection of things you may enjoy once the command line stops feeling foreign. None of it is needed for this course, and none of it is installed for you.

### Oh My Zsh[](#oh-my-zsh)

Command-line shells have been worked on for a very long time. Modern shells such as the [Z shell (Zsh)](https://en.wikipedia.org/wiki/Z_shell) have a whole community that created many plugins to simplify your daily command-line work.

On macOS or Linux, you may want to install [Oh My Zsh](https://ohmyz.sh) to fully unleash the power of your Terminal. It has [plugins](https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins) to integrate with Homebrew, Git, various programming languages like Ruby, PHP, Go, and much more.

On Windows, you can [install Zsh and Oh My Zsh in the WSL](http://kevinprogramming.com/using-zsh-in-windows-terminal/) as well.

### Other tools for the command line lover[](#other-tools-for-the-command-line-lover)

- [`bat`](https://github.com/sharkdp/bat): a `cat` clone with wings
- [`tldr`](https://github.com/tldr-pages/tldr): better `man` pages
- [`fzf`](https://junegunn.github.io/fzf/) to quickly find files
- [`ack`](https://beyondgrep.com) to search for text in files (`grep` alternative)
- [`rsync`](https://rsync.samba.org) for incremental file transfers (`cp` & `scp` alternative)

A Terminal [multiplexer](https://en.wikipedia.org/wiki/Multiplexer) like:

- [tmux](https://github.com/tmux/tmux/wiki) 💙
- [screen](https://www.gnu.org/software/screen/)

![Terminal multiplexer](images/terminal-multiplexer-022fccd37223c3a300a00974d89b988b.png)

## Appendix: Vim[](#appendix-vim)

This appendix is for the curious. Nothing in this course requires Vim — nano does everything the exercises ask for — but if you want to learn the editor rather than merely escape it, this is where to start.

Open a file by running the `vim` command with the path to the file you want to create/edit:

``` lumis
$> vim test.txt
```

### How Vim works[](#how-vim-works)

Vim can be unsettling at first, until you know how it works.

**Let go of your fear. And your mouse**, it’s mostly useless in Vim. You control Vim by **typing**.

The first thing to understand with Vim is that it has *3 modes*:

- **Normal** mode (the one you’re in when Vim starts).
- **Insert** mode (the one to use to insert text).
- **Command** mode (the one to use to save and/or quit).

To go into each mode, use these keys:

| From           | Type  | To go to |
|:---------------|:------|:---------|
| Normal         | `i`   | Insert   |
| Normal         | `:`   | Command  |
| Insert/Command | `Esc` | Normal   |

Since the same keys do different things in different modes, you must always know which one you are in. **The bottom line of the window tells you**: in **Insert** mode, Vim prints `-- INSERT --` in the bottom-left corner; in **Command** mode, it shows the `:` and the command you are typing there; in **Normal** mode, it shows neither, only the name of the file it opened, or nothing at all. Whenever you are lost, press `Esc` and look there.

### Normal mode[](#normal-mode)

The **Normal** mode of Vim is the one you’re in when it starts. What you type in this mode does not go into your file: each key is a command instead, which is why typing into Vim when it has just opened seems to do nothing, or something strange.

![Vim in normal mode](images/vim-normal-mode-c6530f1194d1a91070d1d3c8df39f21e.png)

Note

The `~` characters down the left side of the window are **not** in your file. Vim draws them to mark the lines after the last one, so an empty file is a full screen of them.

To write something, you first have to switch to the **Insert** mode.

💎Tip

At anytime, you can hit the `Esc` key to go back to the **Normal** mode.

### Insert mode[](#insert-mode)

The **Insert** mode is the one in which Vim behaves like the editor you expect: what you type goes into the file.

You enter it from the **Normal** mode, with the key that matches where you want to start typing:

| Command | Effect                                           |
|:--------|:-------------------------------------------------|
| `i`     | **I**nsert before the character under the cursor |
| `a`     | **A**ppend after the character under the cursor  |
| `o`     | **O**pen a new empty line below the current one  |

Vim prints `-- INSERT --` in the bottom-left corner to tell you that you are in this mode. Type your text, then press `Esc` to go back to the **Normal** mode.

![Vim in insert mode](images/vim-insert-mode-b92fc59498474c16f1d7d9692785c062.png)

### Back in normal mode: moving and editing[](#back-in-normal-mode-moving-and-editing)

Now that your file has some text in it, you can move the cursor around with the arrow keys.

You can also use some commands to interact with the text:

| Command | Effect                                             |
|:--------|:---------------------------------------------------|
| `x`     | Delete the character under the cursor              |
| `dw`    | Delete a word, with the cursor on its first letter |
| `dd`    | Delete the complete line the cursor is on          |
| `u`     | Undo the last command                              |

#### Moving without the arrow keys[](#moving-without-the-arrow-keys)

The arrow keys work, but Vim power users move with four letters instead, sitting right under the fingers of your right hand on the home row:

| Key | Moves the cursor |
|:----|:-----------------|
| `h` | Left             |
| `j` | Down             |
| `k` | Up               |
| `l` | Right            |

`h` and `l` are the leftmost and rightmost of the four, which is the easiest way to remember which is which. `j` looks like an arrow pointing down, which takes care of the other two.

This only works in **Normal** mode: in **Insert** mode, those keys type the letters `h`, `j`, `k` and `l` into your file, as they should.

💎Tip

It feels pointless until you stop moving your hand to the arrow keys and back several times a minute. Vim is far from the only program that uses these keys to move around: `less`, `man` pages and many other terminal tools do too, so the habit pays off outside Vim.

### Command mode[](#command-mode)

The **Command** mode, which you can only access from the **Normal** mode, is the one you’ll mostly use to save and/or quit.

To enter the **Command** mode, hit the `:` key. The colon appears at the **bottom of the window**, and so does everything you type after it: a command is never typed into your text. Press `Enter` to run it, or `Esc` to abandon it and go back to the **Normal** mode.

![Typing the :wq command in Vim](images/vim-command-mode-52e33d6dd79d3ce496cb5e83c2b4f6a4.png)

From there, you can use some commands:

| Command     | Effect                                                                |
|:------------|:----------------------------------------------------------------------|
| `q`         | **Q**uit Vim (will fail if you have unsaved modifications)            |
| `w`         | **W**rite (save) the file and all its modifications                   |
| `q!`        | Force (**!**) Vim to **q**uit (any unsaved modification will be lost) |
| `wq` or `x` | **W**rite and **q**uit, i.e. save the file then quit Vim.             |

### Trying it yourself[](#trying-it-yourself)

The quickest way to stop being afraid of Vim is to go through one complete edit from beginning to end. Move to a directory where you can safely create a file, then:

1.  Run `vim test.txt` to open a new, empty file. You are in **Normal** mode: there is no `-- INSERT --` at the bottom of the window.
2.  Press `i` to switch to **Insert** mode. `-- INSERT --` appears in the bottom-left corner.
3.  Type a line of text, for example `Hello from Vim.`
4.  Press `Esc` to go back to **Normal** mode. The `-- INSERT --` indicator disappears.
5.  Type `:wq`. The three characters appear at the bottom of the window instead of in your text. Press `Enter`: Vim saves the file and quits.
6.  Run `cat test.txt` to check that your line is there.

Do it a few times, and the three modes stop being mysterious.

### Learning more[](#learning-more)

You now know enough Vim to open a file, change it and get out again. To go further, Vim comes with its own interactive tutorial, which takes roughly half an hour:

``` lumis
$> vimtutor
```

It is installed together with Vim on most systems. If your own machine does not have it, the [SSH exercise server](/2026/course/104-hello-ssh/) you will connect to later in this course does. [Open Vim](https://openvim.com) is an equivalent tutorial that runs in your browser.

## Appendix: installing the WSL step by step[](#appendix-installing-the-wsl-step-by-step)

This appendix is for **Windows users**, and shows the installation of the [WSL](#install-wsl-windows-only) as it actually happens, command by command, so that you can compare what your screen shows with what it should show. [The official instructions](https://learn.microsoft.com/en-us/windows/wsl/install) are the reference.

### Do you already have it?[](#do-you-already-have-it)

Type `Ubuntu` in the start menu. If an **Ubuntu** application is there and opens on a prompt, **the WSL is already installed** and there is nothing to do here: that application is your command line for this course, as [the last section of this appendix](#open-the-wsl-again-later) shows.

If it is not there, install it as follows.

### Install the WSL itself[](#install-the-wsl-itself)

Type `PowerShell` in the start menu and open **Windows PowerShell**.

![The Windows PowerShell application](images/wsl-powershell-464f43e22380c81950dfb92db9c28b13.png)

Run the installation command in the window that opens:

``` lumis
PS C:\WINDOWS\system32> wsl --install
```

![Installing the WSL](images/wsl-install-0bb7a6f09fa9e81cbfa02f8078d017a8.png)

It downloads and installs the Windows Subsystem for Linux, then enables the Windows components it needs:

![The WSL asking for a reboot](images/wsl-install-reboot-868182f9d938949198cc211b27b765e0.png)

**Reboot your machine before going further**, as the last two lines ask. The components that were just enabled are not active until you do.

### Install Ubuntu[](#install-ubuntu)

After the reboot, open PowerShell again and install the Linux distribution used in this course:

``` lumis
PS C:\WINDOWS\system32> wsl --install -d Ubuntu
```

It asks you for the **username** and **password** of the Linux user account it creates. They have nothing to do with your Windows account: this is a user of the Linux system you just installed.

💎Tip

**If you don’t know what username to pick, we suggest you choose the username shown on your [dashboard](/app)**, the one you will use for the rest of the course. You will type it often, and you will see it in the prompt every time you open the WSL. You can always change it later.

![Creating the default Unix user account](images/wsl-create-user-4228e5a0a072464731c25dd7602444fa.png)

Warning

Did the installation stop with an error instead of asking you for a username? See [if it says virtualization is not enabled](#if-it-says-virtualization-is-not-enabled).

Once the account is created, the installation leaves you in your new Linux system, in that same PowerShell window.

### Open the WSL again later[](#open-the-wsl-again-later)

The installation also put an **Ubuntu** application in your start menu. **This is how you come back to your Linux system** — the next session, or whenever you work on an exercise at home. You do not install anything again, and you do not go through PowerShell: type `Ubuntu` in the start menu and open it.

![The Ubuntu application](images/wsl-ubuntu-app-f686743e9925b5f4e9eea34b9be37657.png)

It opens on the prompt you will be working in for the rest of this course:

![The WSL command line](images/wsl-prompt-88041577217e34a2db662d2aff0fee74.png)

The `jde@example` part names your Linux user and machine, so yours will show the username you chose during the installation.

### If it says virtualization is not enabled[](#if-it-says-virtualization-is-not-enabled)

The installation of Ubuntu may stop with this error:

![The WSL failing to start for lack of virtualization](images/wsl-install-virtualization-error-4a8e26097327b1d2e7d713ac9cfb0973.png)

The WSL runs Linux in a lightweight virtual machine, and your processor can only do that if **virtualization is enabled in your machine’s firmware** (the BIOS or UEFI settings). It is disabled by default on some machines. Nothing you type in Windows can turn it on.

To check, open the **Task Manager**, go to the **Performance** tab and select **CPU**. Look at the **Virtualization** line:

![The Task Manager showing virtualization disabled](images/wsl-virtualization-disabled-d5f35b261f85ef9c31e017edc0585677.png)

If it says `Disabled`, reboot your machine and enter its firmware settings — which key to press depends on the manufacturer, and the boot screen usually says it (typically a function key like F2 or F12). Look for an option named `Virtualization Technology`, `SVM Mode`, `Intel VT-x` or `AMD-V`, enable it, save and reboot. Then run the installation command again.

[Back to top](#top)
