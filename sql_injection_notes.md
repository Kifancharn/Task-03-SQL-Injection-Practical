# SQL Injection – Practical Notes

## 1. Introduction

SQL Injection (SQLi) is a web application security vulnerability that occurs when an application includes untrusted user input directly in an SQL query without proper handling.

An attacker can manipulate the intended SQL query and potentially access database information without authorization.

## 2. How SQL Injection Works

Web applications commonly accept user input through forms, search fields and login pages.

When an application builds SQL queries by directly concatenating user input, an attacker may change the query's intended logic.

### Example of a Vulnerable Query

```sql
SELECT first_name, last_name
FROM users
WHERE user_id = '$id';
```

Here, `$id` represents input supplied by the user.

If the application does not handle that input safely, SQL injection may occur.

## 3. Practical Experiment – DVWA

**Application:** Damn Vulnerable Web Application (DVWA)

**Module:** SQL Injection

**Security Level:** Low

**Test Environment:** Ubuntu 24.04 running through WSL2.

### Test 1 – Normal Input

Input:

```text
1
```

Observation:

The application returned one matching user record.

This represents the expected behaviour for a normal user ID lookup.

### Test 2 – SQL Injection

Input:

```sql
1' OR '1'='1
```

Conceptually, the resulting query becomes:

```sql
SELECT first_name, last_name
FROM users
WHERE user_id = '1' OR '1'='1';
```

Observation:

The application returned five user records instead of one.

### Why Did This Happen?

The condition:

```sql
'1'='1'
```

always evaluates to TRUE.

The injected OR condition changes the filtering logic of the SQL query, allowing multiple records to be returned.

## 4. Comparison of Results

| Test | Input | Result |
|---|---|---|
| Normal query | `1` | One user record |
| SQL Injection | `1' OR '1'='1` | Five user records |

**Finding:** The DVWA SQL Injection module at Low security level is vulnerable to SQL Injection.

## 5. Security Risks

SQL Injection may allow an attacker to:

- Access unauthorized records.
- Bypass application restrictions.
- Retrieve sensitive information.
- Modify or delete database data, depending on database permissions.

## 6. Prevention Techniques

### Prepared Statements

Prepared statements separate SQL query instructions from user-supplied values.

Example using PHP PDO:

```php
$stmt = $pdo->prepare(
    "SELECT first_name, last_name
     FROM users
     WHERE user_id = :id"
);

$stmt->execute(['id' => $id]);

$result = $stmt->fetchAll();
```

The database treats the supplied ID as a parameter rather than executable SQL syntax.

Other security practices include:

1. Validate user input.
2. Use parameterized SQL queries.
3. Apply least-privilege database permissions.
4. Avoid direct SQL string concatenation.
5. Handle database errors securely.
6. Conduct regular application security testing.

## 7. Key Learnings

- Understood the fundamentals of SQL Injection.
- Learned how user input can change SQL query logic.
- Practised SQL Injection in a controlled DVWA environment.
- Observed the difference between normal and injected queries.
- Learned how prepared statements help prevent SQL Injection.

## 8. Conclusion

This practical demonstrated how improper handling of user input can lead to SQL Injection vulnerabilities.

Using DVWA helped me understand the vulnerability through hands-on testing and observe how a simple input can change database query behaviour.

The practical also demonstrated the importance of prepared statements and secure database access practices.

**Testing was conducted only against my own local DVWA lab.**
