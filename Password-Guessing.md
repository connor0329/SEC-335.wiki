# Lab

This lab teaches students to guess passwords by creating custom word lists from target information. Students start by using DNS to find the hostname of a server, then scan it to see what services are running and search for hidden web directories. They use a tool called cewl to pull words from employee biography pages on the target website, then run those words through rsmangler to create variations—adding numbers, changing capitalization, and swapping letters for symbols. Students then use these modified word lists with tools like hydra or medusa to try logging into password-protected web directories and SSH accounts. The lab demonstrates that passwords based on personal information are easier to crack than random strings, and ends with students examining their own password habits to see if they're making similar mistakes.

## Using the known DNS Server (10.0.5.20) perform an nslookup against 10.0.5.21 to determine the hostname

Refer to the top of [[DNS Enumeration]]  to see how we found the open DNS server

<img width="362" height="64" alt="image" src="https://github.com/user-attachments/assets/339c10d9-2f6e-4996-91bf-b4dde822d282" />

## Hacking the Shire Staff

### Wordlists and Dictionaries

Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization.

### cewl

The Custom Wordlist Generator(cewl) included in Kali, crawls websites and creates a custom wordlist. 

#### Use cewl to create a custom wordlist for the shire bio pages

<img width="1160" height="622" alt="image" src="https://github.com/user-attachments/assets/a31267a2-708c-4933-80ee-dd9e0f32b3d2" />

The webpage has multiple other pages within it, Frodo, Pippin, Bilbo, and Samwise
