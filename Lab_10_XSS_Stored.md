# <span style="color:#1a365d;">Title: Stored Cross-Site Scripting in Comment Field with No Encoding</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to Stored Cross-Site Scripting (XSS) in the blog post comment form. User-supplied input in the comment field is saved directly into the backend database and rendered on the blog page without validation or escaping.

The application displays saved comments directly inside the HTML structure of the page.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to any blog post.
2. Locate the comments form.
3. Write a comment and in the text area enter: <script>alert(1)</script>
4. Submit the comment.
5. Re-render the blog post page.
6. Observe that the script executes and the alert dialog appears immediately.

## <span style="color:#2b6cb0;">Proof of Concept</span>
There is a functionality to post comments in each blog post:



![img](images/Lab_10_XSS_Stored/1.png)


If you check the blog post again you see the alert popping:



![img](images/Lab_10_XSS_Stored/2.png)


## <span style="color:#2b6cb0;">Impact</span>
• Permanent execution of JavaScript for all visitors to the page.
• Automated session cookie harvesting.
• Defacement of the web page.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Sanitize all stored content before rendering using a trusted HTML sanitizer library.
2. Escaping HTML characters on output rendering.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 7.2 (High)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: Required (Victim must navigate to the blog post page)
Scope: Changed (Script executes on victim browsers)
Confidentiality Impact: Low (Ability to read non-HttpOnly cookies)
Integrity Impact: Low (Temporary client-side page changes)
Availability Impact: None (No service disruption observed)
