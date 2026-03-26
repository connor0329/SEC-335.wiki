# Lab

MySQL injection (SQLi) is a technique where malicious SQL code is inserted into input fields to manipulate a database's queries. In this lab, it's being used against a deliberately vulnerable PHP application (sqli-labs) to extract sensitive data like usernames and passwords from a MySQL database by exploiting an unsanitized URL parameter (id=1).

## Mysqld config

`mysqld` is the MySQL server daemon (background process) that runs on a host machine and manages access to MySQL databases. It handles all database operations including queries, connections, and data storage, and must be running for any MySQL-dependent application to function.

```bash
sudo systemctl enable mysqld
sudo systemctl start mysqld
sudo mariadb-secure-installation
```

Respond yes to all

## Clone the sqli-labs-php git repository

Cloning the sqli-labs-php Git repository downloads a copy of that project's source code from GitHub to your local Kali machine. It's a pre-built intentionally vulnerable PHP web application designed specifically for practicing SQL injection techniques.

```bash
git clone https://github.com/skyblueee/sqli-labs-php7.git
cd sqli-labs-php7
```

## Edit sql-connections/db-creds.inc to add the db password

```bash
nano /sql-connections/dbcreds-inc
```

## Start the application

```bash
php -S 127.0.0.1:8090 -t .
```

This command starts PHP's built-in development web server, binding it to localhost on port 8090 and serving files from the current directory (`-t` sets the document root), making the sqli-labs application accessible at `http://127.0.0.1:8090`.)

<img width="929" height="338" alt="image" src="https://github.com/user-attachments/assets/86abc821-50d6-464c-9af9-e0662fb7e300" />


## Edit index.php file to have error handling and a debug statement for the raw sql

```bash
nano /week9/sqli-labs-php7/Less-1/index.php
```

<img width="378" height="135" alt="image" src="https://github.com/user-attachments/assets/49376412-321e-401f-bc7a-d7dc611245af" />





