# Lab

## Using the peregrin.took account from last week dump the last 3 entries in the /etc/passwd file

Following last weeks lab we are using peregrin.took's credentials to ssh into 10.0.5.21, because peregrin is a member of the wheel group and allows us root access to be able to perform a /etc/passwd dump

```bash
ssh pergerin.took@10.0.5.21
sudo -i
tail -n 3 /etc/passwd
```

<img width="399" height="61" alt="image" src="https://github.com/user-attachments/assets/9c87552b-e81c-4496-bf5d-c66a30cdfb17" />


* Dumping /etc/passwd displays the system's user account information, including usernames, user IDs, group IDs, home directories, and default shells for each account. In the context of this lab, it helps you identify the users on the target system (like Gandalf, Galadriel, Boromir, etc.) before pairing it with /etc/shadow to attempt password cracking


### Analyzation

From this output you can see the last three user accounts on the system: gandalf.grey (UID/GID 1005), boromir (UID/GID 1006), and galadriel (UID/GID 1007). The x in the second field tells you that their passwords are stored in /etc/shadow rather than here, and all three use /bin/bash as their shell, confirming they are real interactive user accounts worth targeting.


## Dump the last 3 entries in the /etc/shadow file

The /etc/shadow file stores the actual password hashes for each user account, along with metadata like the hashing algorithm used, the salt, and password aging information

```bash
sudo -i 
tail -n 3 /etc/shadow
```

<img width="1101" height="66" alt="image" src="https://github.com/user-attachments/assets/54b1a0dd-07e6-43fb-9a0a-2a1894d0f18b" />

### Analyzation

