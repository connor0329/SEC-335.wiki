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

<img width="321" height="139" alt="image" src="https://github.com/user-attachments/assets/f1853075-2902-4c1f-9c7e-2766ebf9a925" />


## Check Octal Permissions on effective_user and passwd file

Octal permissions are a numeric representation of Linux file permissions where each digit (0-7) represents the combined read (4), write (2), and execute (1) values for the owner, group, and others respectively. For example, `755` means the owner has full permissions (4+2+1=7), while group and others can only read and execute (4+0+1=5)

### effective_user

```bash
stat effective_user
```

<img width="601" height="157" alt="image" src="https://github.com/user-attachments/assets/4bf321e6-8142-4b07-b72d-f863f15708c7" />

The permissions are `0775` meaning the owner and group (both `champuser`) have full rwx permissions, others can only read and execute — and importantly, there is no SUID bit set, so it runs as whoever invokes it

### /usr/bin/passwd

```bash
stat /usr/bin/passwd
```

<img width="561" height="156" alt="image" src="https://github.com/user-attachments/assets/7992a6a8-2158-4dde-b537-db1da555a87b" />

he permissions are `4755` and it's owned by `root` — the leading `4` and the `s` in `rwsr-xr-x` indicate the SUID bit is set, meaning no matter who runs it, it always executes with root's privileges, which is necessary for it to modify `/etc/shadow`

## Modify Ownership and Permission for effective_user

### Ownership

```bash
sudo chown root:root effective_user
```

Changes both the owner and the group to `root` 

### Set suid Bit

```bash
sudo chmod 4775 effective_user
```

This sets the permissions on `effective_user` to `4755` — the `4` enables the SUID bit so the program runs as root regardless of who executes it

### Rerun the program

<img width="277" height="65" alt="image" src="https://github.com/user-attachments/assets/b7bf80b7-1b23-4ecf-acd9-266d1ec09f57" />

Changed from `champuser` to `root`

## Search for SUID programs on Kali

```bash
find / -perm -4000 -type f 2>/dev/null
```

`find /` — search starting from the root directory, covering the entire filesystem   
`-perm -4000` — find files that have the SUID bit set (the 4000 represents the SUID bit in octal)   
`-type f` — only return regular files (not directories or symlinks)   
`2>/dev/null` — redirect any error messages (like "permission denied") to /dev/null, which discards them so your output stays clean

<img width="347" height="543" alt="image" src="https://github.com/user-attachments/assets/c829b69a-9b95-4cdd-849b-373d402f55e5" />
