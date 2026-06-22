# <span style="color:#1a365d;">Title: Access Control Bypass via Unprotected Admin Interface Path</span>

## <span style="color:#2b6cb0;">Description</span>
The administrator interface is accessible to unauthenticated users because the application relies on an unprotected directory path and fails to enforce authorization checks. The URL path is disclosed in public discovery files like robots.txt, allowing anyone to access the administrative control panel.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to /robots.txt on the application URL.
2. Note the disallowed path: Disallow: /administrator-panel
3. Navigate directly to /administrator-panel in the browser.
4. Observe access is granted to the admin panel.
5. Click delete on the user carlos.

## <span style="color:#2b6cb0;">Proof of Concept</span>
The admin panel path is in the robots.txt file:



![img](images/Lab_17_Access_Control_Unprotected_Admin/2.png)


You can delete the user from here:



![img](images/Lab_17_Access_Control_Unprotected_Admin/3.png)


## <span style="color:#2b6cb0;">Impact</span>
• Access to administrative portal without credentials.
• Unauthorized modification or deletion of accounts.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Remove sensitive administrative URLs from robots.txt.
2. Enforce robust server-side authorization checks on all administrative paths.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Access to control console)
Integrity Impact: High (Ability to delete users)
Availability Impact: High (Ability to wipe user data)
