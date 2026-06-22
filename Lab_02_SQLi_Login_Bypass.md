# <span style="color:#1a365d;">Title: SQL Injection Vulnerability in User Authentication Allowing Login Bypass</span>

## <span style="color:#2b6cb0;">Description</span>
The login interface is vulnerable to SQL injection because user-supplied input in the username field is incorporated directly into a backend SQL query without validation or parameterization. This allows an attacker to inject SQL syntax to bypass authentication checks and login as any existing user, including the administrator.

The application executes the following query when a login attempt is made:

SELECT * FROM users WHERE username = 'wiener' AND password = 'arbitrarypassword'

By injecting SQL comment characters into the username parameter, an attacker can modify the logic of the query to ignore password validation.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to the login page of the application.
2. Enter the value administrator'-- in the username field.
3. Enter any random value in the password field.
4. Intercept the request using Burp Suite and observe the POST payload.
5. Forward the request to the application.
6. Observe that the login completes successfully, granting access to the administrative account.

## <span style="color:#2b6cb0;">Proof of Concept</span>
The login functionality works with a POST request:



![img](images/Lab_02_SQLi_Login_Bypass/1.png)


Using the following payload in the password field it is possible to login:

```
'+or'1'='1
```



![img](images/Lab_02_SQLi_Login_Bypass/2.png)


## <span style="color:#2b6cb0;">Impact</span>
• Complete authentication bypass.
• Unauthorized access to administrative privileges.
• Exposure of all user accounts and profile data.
• Potential for data theft, modification, or deletion.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Use parameterized queries (prepared statements) for authentication checks.
2. Do not dynamically concatenate user inputs into SQL query strings.
3. Implement account lockout and logging for security audits.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Unauthorized access to administrative data)
Integrity Impact: High (Can modify user accounts and databases)
Availability Impact: High (Can delete databases or shut down accounts)
