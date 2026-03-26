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

The two added lines (error_reporting(E_ALL) and ini_set('display_errors', 1)) force PHP to display all errors directly in the browser, which is essential for SQLi testing because it exposes database error messages that reveal information about the query structure.

## Display login name and password for an arbitrary user 

`127.0.0.1/Less-1?id=1'--+`

<img width="980" height="361" alt="image" src="https://github.com/user-attachments/assets/526af4a4-cee6-48c0-9d25-86d239a235f9" />

This payload fetches the normal result for id=1, but the injected single quote (') and comment (--+) confirm the site is vulnerable — if the page loads without error, it means the database interpreted the injected characters as SQL syntax rather than plain text input, proving the parameter is unsanitized and open to injection.

## Error condition when columns are exceeded

`http://127.0.0.1:8090/Less-1?id=1' ORDER BY 4--+`


<img width="979" height="268" alt="image" src="https://github.com/user-attachments/assets/f5a314e3-7f3f-4c11-bd80-4e4db3fded0c" />


## A Union select that displays your own value for login name and password

`http://127.0.0.1:8090/Less-1?id=-1' UNION SELECT 1,'yourname','yourpassword'--+`

<img width="984" height="321" alt="image" src="https://github.com/user-attachments/assets/b5e173a2-fee7-401a-a02c-c74c7abfccba" />


UNION SELECT appends a second query that injects your own values into the three columns the original query expects — the 1 fills the first column (typically an ID), and 'yourname'/'yourpassword' fill the login and password fields, causing the page to display your injected values as if they were pulled from the database.

## Union that displays MySQL user and database

`http://127.0.0.1:8090/Less-1?id=-1' UNION SELECT 1,user(),database()--+`

<img width="986" height="363" alt="image" src="https://github.com/user-attachments/assets/55784ffd-4385-42ac-83dd-b087db48de28" />


By using `id=-1` (a non-existent record), the original query returns no results, forcing the database to display the results of the `UNION SELECT` instead — which pulls the current MySQL user (`user()`) and database name (`database()`) as built-in SQL functions, displaying them in the login name and password fields on the page.

* The `1` is just a placeholder for the first column (which the page doesn't display)







