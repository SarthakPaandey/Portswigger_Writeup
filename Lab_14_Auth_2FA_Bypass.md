# <span style="color:#1a365d;">Title: Multi-Factor Authentication Bypass via Direct URL Access</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to a 2FA bypass because it assigns a validated session cookie after the first password check, before the user completes the 2FA step. The application does not check the user's 2FA status before serving the /my-account page, allowing direct navigation to bypass the MFA prompt.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to the login page and enter target user credentials.
2. After submitting the password, observe redirection to the 2FA code entry page: /login2
3. Manually edit the browser URL path to: /my-account
4. Press Enter.
5. Observe that you are granted access to the account dashboard, bypassing the 2FA page.

## <span style="color:#2b6cb0;">Proof of Concept</span>
After authenticating we find there are 2 pages: “/” and “/my-account?id=wiener”:



![img](images/Lab_14_Auth_2FA_Bypass/2.png)


After logging in as carlos we have to send the security code:



![img](images/Lab_14_Auth_2FA_Bypass/3.png)


We can access / and then click “Home”:




![img](images/Lab_14_Auth_2FA_Bypass/4.png)


## <span style="color:#2b6cb0;">Impact</span>
• Complete bypass of two-factor authentication (2FA/MFA) controls.
• Unauthorized access using compromised passwords.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Ensure session states are marked as 'incomplete' or 'unverified' until the 2FA token is submitted.
2. Restrict access to all post-login pages unless the 2FA state flag is verified as active on the server.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Access to account data)
Integrity Impact: High (Access to update account details)
Availability Impact: High (Access to delete account)
