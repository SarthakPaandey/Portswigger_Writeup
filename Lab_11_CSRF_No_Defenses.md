# <span style="color:#1a365d;">Title: Cross-Site Request Forgery (CSRF) on Email Update with No Defenses</span>

## <span style="color:#2b6cb0;">Description</span>
The application's email update endpoint is vulnerable to CSRF because it executes state-changing operations via POST requests without validating anti-CSRF tokens or checking origins. An attacker can construct a malicious site that sends an automated request to update an authenticated user's email.

The application executes: POST /my-account/change-email with only the email parameter.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Log in to the application.
2. Intercept the POST /my-account/change-email request.
3. Create an exploit HTML file hosting an auto-submitting form targeting this URL.
4. Set the email value in the form to: attacker@evil.com
5. Host the HTML file on the exploit server.
6. Deliver the link to the logged-in victim.
7. Observe that the victim's email address updates silently.

## <span style="color:#2b6cb0;">Proof of Concept</span>


## <span style="color:#2b6cb0;">Impact</span>
• Account takeover via email redirection for password resets.
• Unauthorized modification of user profiles.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Implement unique, session-linked anti-CSRF tokens for all state-changing endpoints.
2. Apply SameSite=Lax or SameSite=Strict flags to session cookies.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 8.1 (High)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: Required (Victim must visit the malicious link)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Account takeover via email modification)
Integrity Impact: High (Changes user details)
Availability Impact: None (No service disruption observed)
