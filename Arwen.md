# Finding possible vulnerabilities

<img width="444" height="258" alt="image" src="https://github.com/user-attachments/assets/2532f2c4-1f62-4b57-9483-ef943485883f" />

Im going to be exploiting the http service 

# Finding a possible exploitable directory

<img width="403" height="354" alt="image" src="https://github.com/user-attachments/assets/ae2affdc-8d4e-4b86-aa9e-5815025cf2dc" />
 
The /admin directory is our target

# Credentials found using the /admin directory

<img width="482" height="235" alt="image" src="https://github.com/user-attachments/assets/e21ed9a9-9483-4bb1-9970-76da40fcbc7b" />

<img width="310" height="56" alt="image" src="https://github.com/user-attachments/assets/9e8d0cf9-b4c6-4211-97e2-45ef71d88435" />

# Finding the Gitea port and using it 

<img width="752" height="341" alt="image" src="https://github.com/user-attachments/assets/38a86526-d93b-451a-8525-d9e2f578953e" />

<img width="1003" height="463" alt="image" src="https://github.com/user-attachments/assets/564449c4-df34-42bf-ba30-f2afc2a56b98" />

# Creating a repo and adding a git post-receive hook

<img width="979" height="300" alt="image" src="https://github.com/user-attachments/assets/cfadd093-f553-4706-8372-c8457c57c2ec" />

<img width="876" height="154" alt="image" src="https://github.com/user-attachments/assets/8193c7d5-ac04-4196-bb7c-61c9e64e8420" />

# Exploiting a Gitea post-receive Git Hook to obtain a reverse shell on a target machine

<img width="958" height="587" alt="image" src="https://github.com/user-attachments/assets/97dfc924-ec08-467a-b3d4-170ea1b1015f" />

# Finding ssh credentials by examining the app.ini file

<img width="767" height="362" alt="image" src="https://github.com/user-attachments/assets/c0b14d84-2d5b-4447-bb82-f430f2e701cc" />

# Finding the user flag using the ssh credentials from the app.ini file

<img width="493" height="466" alt="image" src="https://github.com/user-attachments/assets/b372de00-1627-4f4f-927f-e4926eb47845" />

# Finding the root flag using an Escalation from a git user shell to root by exploiting a sudo privilege escalation vulnerability

<img width="343" height="146" alt="image" src="https://github.com/user-attachments/assets/404c01be-411b-45f0-8f21-3b14e7183e64" />




