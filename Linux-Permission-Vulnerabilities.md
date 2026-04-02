# Lab

## suid Programs

SUID (Set User ID) programs are executables that run with the permissions of the file's owner rather than the user who launched them. This is useful for programs like `/usr/bin/passwd` that need root privileges to modify system files, but it can be a security risk if exploited, as it can allow a normal user to execute code with elevated privileges.

### effective_user.c

A `.c` file is a source code file written in the C programming language, which must be compiled into a binary executable before it can be run

<img width="283" height="362" alt="image" src="https://github.com/user-attachments/assets/c5ceaec1-9cff-4175-8fb8-16e595620f21" />

This program calls geteuid() to get the effective user ID of the running process, then uses getpwuid() to look up the corresponding username from the system's password database — if found, it prints the username with puts(pw->pw_name), and if the lookup fails for any reason, it prints "Error" instead.

#### Compile the file 

```bash
gcc effective_user.c -o effective_user
```

This command compiles the `effective_user.c` source code file using the GCC compiler and outputs (`-o`) the resulting executable as a file named `effective_user`, which can then be run directly from the terminal

#### Usage

