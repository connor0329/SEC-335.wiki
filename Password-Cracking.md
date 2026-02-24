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
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```

* rockyou.txt is a famous wordlist that comes from a real 2009 data breach of the RockYou company where over 32 million plaintext passwords were leaked
* On Kali Linux it comes pre-installed at /usr/share/wordlists/rockyou.txt as part of the OS

```bash
john --show unshadowed.txt
```
<img width="742" height="240" alt="image" src="https://github.com/user-attachments/assets/5b127821-eeba-4e6d-8b53-e362d0769dc2" />

## Using python rehash gandalfs password 

<img width="884" height="66" alt="image" src="https://github.com/user-attachments/assets/3346d0f8-b862-49d6-9f45-35a1ecae1bb9" />

* Compare this to the below hashed password you'll notice they're the same 

### Gandalfs password 

<img width="1106" height="119" alt="image" src="https://github.com/user-attachments/assets/80565041-2e48-4814-92bd-8ce2e4dd958c" />


This is to demonstrate that you understand the process by showing that when you take the plaintext password, combine it with the same salt and rounds from the shadow file, you get the exact same hash that's stored in `/etc/shadow`

## Run hashcat against unshadowed.txt

hashcat is a fast, open-source password cracking tool that uses your CPU or GPU to crack password hashes through methods like dictionary attacks, brute force, and rule-based attacks. It's considered more powerful than JtR in many cases because it can leverage the GPU for massively parallel processing, making it significantly faster at cracking hashes.

```bash
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt
```

`-m 1800` — specifies the hash type; 1800 corresponds to sha512crypt which is the $6$ format used in the shadow file   
`-a 0` — specifies the attack mode; 0 means dictionary attack, meaning it will go through the wordlist line by line   
`-o cracked.txt` — output flag; any successfully cracked passwords will be saved to a file called cracked.txt

<img width="1041" height="83" alt="image" src="https://github.com/user-attachments/assets/c58db6e0-89af-49da-a238-fb9a1b964ca9" />



