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

This shows the actual password hashes for the same three users. Breaking down the format, each entry follows the pattern username:$algorithm$rounds=N$salt$hash, so for example with galadriel you can see:

* `6` — indicates the SHA-512 hashing algorithm is being used
* `rounds=1000` — the number of times the hashing function was applied (makes brute forcing slower)
* `poPWvLT/CfA/sxS/` — this is the salt (random data mixed in before hashing)
* Everything after the final `$` is the actual hashed password

The numbers at the end (like 19143:0:99999:7:::) are password aging fields — things like last changed date, minimum/maximum password age, and expiration warnings. This is exactly the data you'll feed into JtR or Hashcat to attempt cracking.

## Copy the two excerpts to a week6 directory on kali and name them etc_passwd.txt and etc_shadow.txt

```bash
mkdir week6
cd week6
```

### etc_passwd.txt

<img width="654" height="74" alt="image" src="https://github.com/user-attachments/assets/213680ef-9a4e-47fe-9115-ca91f6da8b25" />

### etc_shadow.txt

<img width="1109" height="70" alt="image" src="https://github.com/user-attachments/assets/4a0900ee-85d2-4622-9611-bc911c4076f9" />

## Use unshadow to combine both etc_passwd.txt and etc_shadow.txt 

`unshadow` is a utility that combines the `etc_passwd.txt` and `etc_shadow.txt` files into a single file that John the Ripper can parse, since JtR needs both the username info and the password hash together in one place

```bash
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt
```

## Run John the Ripper against unshadowed.txt

John the Ripper (JtR) is a popular open-source password cracking tool that takes password hashes and attempts to reverse them back into plaintext by hashing wordlist entries and comparing them against the target hash. In this lab, it's being used by feeding it the unshadowed file (which combines /etc/passwd and /etc/shadow) along with a wordlist like rockyou.txt, so it can systematically try thousands of passwords until it finds a match.

```bash
john --wordlist=/usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt unshadowed.txt
```

* SecLists is a collection of multiple types of lists used in security testing — things like wordlists, usernames, passwords, fuzzing payloads, and more, all compiled into one package
* It's maintained by the security community and is essentially a go-to toolkit of pre-made lists so you don't have to hunt down individual wordlists yourself.

