# <span style="color:#1a365d;">Title: JWT Signature Verification Bypass via Algorithm none</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to JWT signature bypass because the server accepts tokens with the header 'alg': 'none'. This allows an attacker to forge a token, specify the algorithm as 'none', remove the signature signature, and elevate their privileges to administrator.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Capture an authenticated request containing the JWT session cookie.
2. Send to Burp Repeater and open the JWT Editor extension.
3. Modify the JWT Header to set 'alg': 'none'.
4. Modify the JWT Payload to set 'sub': 'administrator'.
5. Remove the signature segment (all characters after the second dot) but keep the trailing dot.
6. Replace the session cookie value with the modified JWT.
7. Send the request to access the admin page.

## <span style="color:#2b6cb0;">Proof of Concept</span>
![img](images/Lab_16_JWT_Flawed_Verification/2.png)




![img](images/Lab_16_JWT_Flawed_Verification/3.png)


Then delete everything after the second “.” character (that is the signature):

```
eyJraWQiOiIzNjlmMmFjZC1hZTUwLTQ4YzctYTM2Ny04NTczYzllNTc0ZmQiLCJhbGciOiJub25lIn0.eyJpc3MiOiJwb3J0c3dpZ2dlciIsInN1YiI6ImFkbWluaXN0cmF0b3IiLCJleHAiOjE2ODM3ODk4MzB9.
```



![img](images/Lab_16_JWT_Flawed_Verification/4.png)


Access the admin panel and delete the user:



![img](images/Lab_16_JWT_Flawed_Verification/5.png)


## <span style="color:#2b6cb0;">Impact</span>
• Privilege escalation to administrator.
• Bypassing all authentication logic.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Explicitly configure the JWT library to reject tokens with 'alg': 'none'.
2. Enforce a whitelist of valid cryptographic signing algorithms.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Administrative access)
Integrity Impact: High (Data modification)
Availability Impact: High (System deletion controls)
