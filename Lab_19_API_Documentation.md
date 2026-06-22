# <span style="color:#1a365d;">Title: Unauthorized API Access via Exposed Interactive Documentation</span>

## <span style="color:#2b6cb0;">Description</span>
The application exposes interactive Swagger/OpenAPI documentation on a public endpoint. This documentation lists hidden API endpoints and parameters (e.g. user deletion methods) that lack proper server-side authentication, allowing an attacker to execute them.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Intercept a user profile update request (e.g., PATCH /api/user/wiener).
2. Test folder directories in the API path to discover the documentation (e.g., navigate to /api).
3. View the returned API documentation.
4. Locate the delete endpoint: DELETE /api/user/{username}.
5. In Burp Repeater, execute: DELETE /api/user/carlos.
6. Confirm the request succeeds and deletes the user.

## <span style="color:#2b6cb0;">Proof of Concept</span>
Below is the screenshot confirming the successful exploitation and completion of the lab:

![Completed Lab](images/Lab_19_API_Documentation/1.png)


## <span style="color:#2b6cb0;">Impact</span>
• Access to undocumented endpoints.
• Ability to perform administrative actions.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Disable public access to Swagger or API documentation endpoints in production.
2. Implement authorization tokens for all API methods.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 7.5 (High)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: None (No confidentiality impact)
Integrity Impact: High (User account deletion)
Availability Impact: None (No service disruption)
