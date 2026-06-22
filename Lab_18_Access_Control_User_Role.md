# <span style="color:#1a365d;">Title: Access Control Bypass via User Role Request Cookie Modification</span>

## <span style="color:#2b6cb0;">Description</span>
The application's authorization model is vulnerable because privilege checks rely on a client-side parameter (Admin=false cookie). Because the server trusts this parameter without validation, an attacker can modify it to escalate privileges to administrator.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Log in to the application.
2. Intercept the request and locate the Admin cookie.
3. Change the value from Admin=false to Admin=true.
4. Forward the modified request.
5. Navigate to the /admin path.
6. Verify access is allowed and delete the user carlos.

## <span style="color:#2b6cb0;">Proof of Concept</span>
After logging in we see a redirection where the value of the cookie “Admin” is set to “false”:



![img](images/Lab_18_Access_Control_User_Role/2.png)

Changing it to “true”, we can see and visit the admin panel to delete the user:






![img](images/Lab_18_Access_Control_User_Role/3.png)
![img](images/Lab_18_Access_Control_User_Role/4.png)


## <span style="color:#2b6cb0;">Impact</span>
• Full administrative privilege escalation.
• Unauthorized access to restricted backend controls.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Perform privilege and role authorization checks strictly on the server side using session records.
2. Avoid sending role flags in client-controlled cookies or parameters.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Administrative data access)
Integrity Impact: High (User account changes)
Availability Impact: High (User deletion capabilities)
