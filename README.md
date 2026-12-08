# Task 03 – SQL Injection Practical using DVWA

## 1. Project Overview

This project demonstrates a practical understanding of **SQL Injection (SQLi)** using Damn Vulnerable Web Application (DVWA) in a local Ubuntu environment.

The objective is to understand how SQL Injection vulnerabilities occur, demonstrate their impact in a controlled lab environment, and learn how developers can prevent them using secure coding practices.

## 2. Lab Environment

| Component | Version / Configuration |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Environment | WSL2 |
| Web Server | Apache 2.4.58 |
| Database | MariaDB 10.11.14 |
| PHP | 8.3.6 |
| Application | DVWA |
| Browser | Google Chrome |
| SQL Injection Security Level | Low |

## 3. Tools and Technologies

- Ubuntu Linux
- Windows Subsystem for Linux (WSL2)
- Apache Web Server
- MariaDB Database Server
- PHP
- DVWA (Damn Vulnerable Web Application)
- SQL

## 4. Lab Setup

### Step 1: Update Ubuntu

Updated the Ubuntu package repositories and installed available updates.

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install Apache

```bash
sudo apt install apache2 -y
```

Verified Apache:

```bash
apache2 -v
sudo service apache2 status
```

Tested Apache using:

```bash
curl -I http://localhost
```

### Step 3: Install MariaDB

```bash
sudo apt install mariadb-server -y
```

Verified the installation:

```bash
mariadb --version
sudo service mariadb status
```

### Step 4: Install PHP and Required Extensions

```bash
sudo apt install php libapache2-mod-php php-mysql php-gd php-curl php-mbstring php-xml php-zip -y
```

Verified PHP:

```bash
php -v
```

Tested PHP integration with Apache using a temporary PHP information page.

### Step 5: Download DVWA

```bash
cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git dvwa
```

Configured application ownership and permissions:

```bash
sudo chown -R www-data:www-data /var/www/html/dvwa

sudo find /var/www/html/dvwa -type d -exec chmod 755 {} \;

sudo find /var/www/html/dvwa -type f -exec chmod 644 {} \;
```

### Step 6: Configure DVWA

Navigated to the configuration directory:

```bash
cd /var/www/html/dvwa/config
```

Created the configuration file:

```bash
sudo cp config.inc.php.dist config.inc.php
sudo chown www-data:www-data config.inc.php
```

Configured the database connection:

| Parameter | Value |
|---|---|
| Database Host | 127.0.0.1 |
| Database Name | dvwa |
| Database User | dvwa |
| Database Port | 3306 |

### Step 7: Create the DVWA Database

Connected to MariaDB:

```bash
sudo mariadb
```

Executed the following SQL commands:

```sql
CREATE DATABASE dvwa;

CREATE USER 'dvwa'@'127.0.0.1'
IDENTIFIED BY 'p@ssw0rd';

GRANT ALL PRIVILEGES ON dvwa.*
TO 'dvwa'@'127.0.0.1';

FLUSH PRIVILEGES;

SHOW DATABASES;
```

Verified database connectivity using:

```bash
mariadb -h 127.0.0.1 -u dvwa -p
```

Successfully connected using the dedicated DVWA database account.

### Step 8: Initialize DVWA

Opened the application:

http://localhost/dvwa/setup.php

Initialized the database using the **Create / Reset Database** option.

Logged in with the default DVWA application credentials:

- Username: `admin`
- Password: `password`

Configured the DVWA security level to **Low**.

## 5. SQL Injection Practical

### What is SQL Injection?

SQL Injection is a web application vulnerability that occurs when untrusted user input is incorporated into SQL queries without proper handling.

An attacker may manipulate the SQL query logic to access information that should not normally be available.

### Test 1: Normal User Input

Opened the SQL Injection module:

http://localhost/dvwa/vulnerabilities/sqli/

Entered the following value in the User ID field:

```text
1
```

**Observation:**

The application returned one matching user record.

This established the normal application behaviour.

### Test 2: SQL Injection Payload

Entered the following test payload:

```sql
1' OR '1'='1
```

**Observation:**

The application returned five user records instead of one.

The condition `'1'='1'` is always true. Because the application incorporates the input directly into its SQL query, the injected condition changes the query's intended filtering logic.

### Conceptual SQL Query

A vulnerable application may construct a query like:

```sql
SELECT first_name, last_name
FROM users
WHERE user_id = '$id';
```

After injection, the query becomes:

```sql
SELECT first_name, last_name
FROM users
WHERE user_id = '1' OR '1'='1';
```

The additional condition evaluates to TRUE, resulting in multiple records being returned.

## 6. Test Results

| Test | Input | Observed Result |
|---|---|---|
| Normal input | `1` | One user record |
| SQL Injection | `1' OR '1'='1` | Five user records |

**Finding:** The application is vulnerable to SQL Injection at the Low security level.

## 7. Security Impact

SQL Injection can potentially allow attackers to:

- Access unauthorized database records.
- Bypass application-level restrictions.
- Retrieve sensitive information.
- Modify or delete database records, depending on database permissions and query functionality.

## 8. SQL Injection Prevention

Developers should use the following security practices:

1. Use prepared statements and parameterized queries.
2. Validate user input.
3. Apply the principle of least privilege to database accounts.
4. Avoid dynamically concatenating untrusted input into SQL queries.
5. Handle database errors securely.
6. Perform regular security testing.

### Example: Secure PHP PDO Query

```php
$stmt = $pdo->prepare(
    "SELECT first_name, last_name
     FROM users
     WHERE user_id = :id"
);

$stmt->execute(['id' => $id]);

$result = $stmt->fetchAll();
```

Prepared statements separate SQL instructions from user-supplied values, preventing those values from changing the intended SQL query structure.

## 9. Key Learnings

Through this practical exercise, I learned:

- How to install and configure a LAMP environment.
- How Apache, PHP and MariaDB work together.
- How to install and configure DVWA.
- How SQL Injection vulnerabilities occur.
- How manipulated input can change SQL query logic.
- How to identify SQL Injection through controlled testing.
- Why prepared statements are important for secure application development.

## 10. Screenshots and Evidence

Practical screenshots are available in the `screenshots` directory.

The evidence includes:

- DVWA installation and setup.
- Normal SQL input and output.
- SQL Injection payload and output.
- DVWA security configuration.

## 11. Conclusion

This practical demonstrated how SQL Injection can manipulate database queries when an application does not properly handle user input.

Using DVWA in a controlled local environment helped me understand the vulnerability, observe its impact and learn how prepared statements can prevent SQL Injection.

**All testing was performed on my own local DVWA lab using Ubuntu WSL2.**

---

**Project:** Cybersecurity Practical – Task 03  
**Topic:** SQL Injection  
**Application:** Damn Vulnerable Web Application (DVWA)
