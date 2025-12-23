# Linux Shell  
Assignment 2

Name: Srijan Verma  
Roll No: 2024UCM2361  
Subject: CS242  
Assignment: 2  

---

## Overview

This project implements a custom Linux shell in C that supports basic shell functionalities such as environment variables, directory navigation, command history, piping, redirection, and execution of common Linux commands.

---

## Compilation and Execution

```bash
gcc -o 2024UCM2361 200101070_Assign2.c
./2024UCM2361
```

---

## Features Implemented

### Environment Variables

Set environment variable:
```bash
setenv HOME
```

Print environment variable:
```bash
printenv HOME
echo $HOME
```

Supported variables: HOME, SHELL, TERM, USER

---

### Directory Navigation (cd)

Supported commands:
```bash
cd ~
cd
cd ..
cd..
cd dirname
cd /absolute/path
```

---

### Command History

```bash
history
```

---

### Exit Shell

```bash
exit
quit
x
```

---

### Piping

Single-level piping supported.

```bash
ls -lha | sort
ls -lha | wc
```

---

### Input / Output Redirection

```bash
ls -l >output.txt
ls -l >>output.txt
cat <input.txt
cat <input.txt>output.txt
```

---

### Supported Commands

man, which, chsh, whereis, passwd, date, cal, clear, sleep, history,
apropos, exit, logout, shutdown, ls, cat, more, less, touch, cp, mv,
rm, script, find, mkdir, cd, pwd, rmdir, chmod, grep

Note: Do not use quotes with grep or echo.

---

### Help Command

```bash
help
```

---

## Limitations

- Fixed input buffer size
- Very long commands may cause unexpected behavior
- Restart shell if an error occurs

---

Thank you.
