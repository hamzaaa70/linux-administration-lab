# Day 2: Linux Filesystem and Directory Management

Today I practised working with the Linux filesystem using Ubuntu.

My main goal was to understand how Linux organizes files and directories and how to manage them through the terminal.

## What I learned

I learned that Linux has a hierarchical filesystem that starts from the root directory `/`.

I also explored some important directories:

- `/home` – stores users' personal files.
- `/etc` – contains system configuration files.
- `/var` – stores changing data, including logs.
- `/tmp` – used for temporary files.
- `/usr` – contains many installed programs and utilities.
- `/root` – the home directory of the root user.

I also learned the difference between absolute and relative paths.

An absolute path starts from `/`, while a relative path depends on my current location.

## Commands I practised

| Command | What I used it for |
|---|---|
| `pwd` | Checking my current location |
| `ls` | Listing files and directories |
| `ls -lah` | Viewing detailed directory information |
| `cd` | Moving between directories |
| `mkdir` | Creating directories |
| `touch` | Creating files |
| `cat` | Reading file contents |
| `cp` | Copying files |
| `mv` | Renaming or moving files |
| `file` | Identifying file types |
| `echo` | Writing text into a file |

## My practical work

I created a working directory called `cloud-ops-lab` inside my home directory.

Inside it, I created four directories:

- app
- logs
- backup
- config

I then created some sample application files and practised copying and renaming a file.

My final directory structure was:

```text
cloud-ops-lab/
├── app/
│   ├── index.html
│   └── notes.txt
├── backup/
│   └── deployment-notes.txt
├── config/
│   └── app.conf
└── logs/
    └── application.log
```

I also wrote the text "Cloud deployment testing" into a file, displayed its contents using `cat`, copied it into the backup directory and renamed the copied file.

Finally, I used the `file` command to check its type.

## Problems I encountered

At first, I tried creating a directory while I was inside `/home` and received a permission denied error.

I checked the directory and realized that I needed to work inside my own home directory. I used `cd ~` and successfully created my lab there.

I also accidentally typed `files` instead of `file`. The terminal showed that the command was not found. After correcting the command, it worked.

These mistakes helped me understand that the current directory, permissions and correct command spelling matter when working in Linux.

## Why this matters in Cloud Engineering

Cloud Engineers regularly work with application directories, configuration files, logs and backups on Linux servers.

Understanding the filesystem is important when deploying applications, investigating problems and managing server files.

## Progress

Day 2 completed — Linux Filesystem and Directory Management.

**Next focus:** Linux users, groups and file permissions.
