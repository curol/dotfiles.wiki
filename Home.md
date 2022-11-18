# Dotfiles Wiki

## Dotfiles

Dotfiles are plain text configuration files.
Typically, we use them for things like our shell, ~/.zshrc, our editor in ~/.vimrc, and many others.
They are called "dotfiles" as they typically are named with a leading . making them hidden files on your system, although this is not a strict requirement.

## Shell

In computing, a shell is a computer program that exposes an operating system's services to a human user or other programs.
It is named a shell because it is the outermost layer around the operating system.
A Unix shell is a command-line interpreter or shell that provides a command line user interface for Unix-like operating systems.
The term command-line interpreter (CLI) is applied to computer programs designed to interpret a sequence of lines of text which may be entered by a user, read from a file or another kind of data stream.
Generally, a shell is a program that executes other programs in response to text commands.

A interactive shell is invoked whenever we open a new terminal.
A non-interactive shell is invoked whenever we execute a script.

Three common shells are:

- Bourne Shell (sh)

- Bash (Bourne Again Shell)

- Zsh (Z Shell)

## Zsh Startup Files

Zsh also has a list of files it will execute at shell startup in sequence.
The environment variable `ZDOTDIR` is where the config files are located.
If ZDOTDIR is not set, then the directory $HOME is the location for the config files.

There are three types of shells:

- An **interactive login shell** is a new shell session which reads commands from standard input for user interaction.

- An **interactive non-login shell** is a subshell which are exectued when you run a command like `zsh` in an existing session.

- A **shell script** (a file containing shell commands) is run, then it is neither a login shell nor an interactive one.

```txt
+----------------+-----------+-----------+------+
|                |Interactive|Interactive|Script|
|                |login      |non-login  |      |
+----------------+-----------+-----------+------+
|/etc/zshenv     |    A      |    A      |  A   |
+----------------+-----------+-----------+------+
|~/.zshenv       |    B      |    B      |  B   |
+----------------+-----------+-----------+------+
|/etc/zprofile   |    C      |           |      |
+----------------+-----------+-----------+------+
|~/.zprofile     |    D      |           |      |
+----------------+-----------+-----------+------+
|/etc/zshrc      |    E      |    C      |      |
+----------------+-----------+-----------+------+
|~/.zshrc        |    F      |    D      |      |
+----------------+-----------+-----------+------+
|/etc/zlogin     |    G      |           |      |
+----------------+-----------+-----------+------+
|~/.zlogin       |    H      |           |      |
+----------------+-----------+-----------+------+
|                |           |           |      |
+----------------+-----------+-----------+------+
|                |           |           |      |
+----------------+-----------+-----------+------+
|~/.zlogout      |    I      |           |      |
+----------------+-----------+-----------+------+
|/etc/zlogout    |    J      |           |      |
+----------------+-----------+-----------+------+
```%
