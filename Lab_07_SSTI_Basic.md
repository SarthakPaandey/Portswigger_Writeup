# <span style="color:#1a365d;">Title: Server-Side Template Injection in Dynamic Notification Allowing Code Execution</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to Server-Side Template Injection (SSTI) in the message parameter. User input is directly concatenated into a backend ERB (Ruby) template context rather than being handled as variable data. This allows an attacker to inject template instructions to execute arbitrary code on the server.

The application evaluates the input within an ERB template context:

"Hello, " + message

By submitting ERB directives, the attacker executes Ruby system calls.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Identify a GET parameter reflected in a page response (e.g. message).
2. Test for ERB evaluation by entering <%= 7*7 %> in the parameter.
3. Observe that the page renders 49, indicating active evaluation.
4. Construct a command payload to delete the target file: <%= system("rm /home/carlos/morale.txt") %>
5. URL-encode the payload: %3c%25%3d+system(%22rm+/home/carlos/morale.txt%22)+%25%3e
6. Send the request and verify execution.

## <span style="color:#2b6cb0;">Proof of Concept</span>


## <span style="color:#2b6cb0;">Impact</span>
• Full Remote Code Execution (RCE) on the server.
• Exposure of backend source code and server configurations.
• Control over application resources.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Do not dynamically construct templates by concatenating user inputs.
2. Use pre-defined, static template designs and pass user input variables as parameters.
3. Run the template engine under strict sandboxed restrictions.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Full access to files and configurations)
Integrity Impact: High (Ability to modify and delete files)
Availability Impact: High (Ability to stop services or delete code)
