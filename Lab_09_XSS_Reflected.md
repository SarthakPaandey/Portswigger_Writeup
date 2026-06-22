# <span style="color:#1a365d;">Title: Reflected Cross-Site Scripting in Search Query with No Encoding</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to Reflected Cross-Site Scripting (XSS) in the search query output. User input provided in the search parameter is reflected directly in the HTML response without validation, sanitization, or HTML entity encoding.

The application displays: <h1>Search results for: '<query>'</h1>

By submitting html script tags, the script is rendered and executed in the browser.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to the homepage of the application.
2. Locate the search input box.
3. Input the following script payload: <script>alert(1)</script>
4. Submit the search query.
5. Observe the browser alert dialog pop up, verifying execution of the script.

## <span style="color:#2b6cb0;">Proof of Concept</span>
There is a search functionality that takes the user input and uses it to generate the next HTML code:





![img](images/Lab_09_XSS_Reflected/1.png)
![img](images/Lab_09_XSS_Reflected/2.png)


Searching “<script>alert(1)</script>” you see the alert popping:





![img](images/Lab_09_XSS_Reflected/3.png)
![img](images/Lab_09_XSS_Reflected/4.png)


## <span style="color:#2b6cb0;">Impact</span>
• Execution of arbitrary JavaScript in the victim's session context.
• Session hijacking via cookie theft.
• Redirection of users to phishing sites.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Implement context-aware HTML entity encoding for all user inputs before rendering them on pages.
2. Configure a strong Content Security Policy (CSP) header.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 6.1 (Medium)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: Required (Victim must visit the crafted URL)
Scope: Changed (Executes script in the context of the user's browser)
Confidentiality Impact: Low (Access to current session variables)
Integrity Impact: Low (Can modify page structure temporarily)
Availability Impact: None (No service disruption observed)
