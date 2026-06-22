# <span style="color:#1a365d;">Title: Blind OS Command Injection in Feedback Form with Output Redirection</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to Blind OS Command Injection in the feedback form's email parameter. User-supplied input is executed in a background system command without proper sanitization. Because the process is run asynchronously, the output is not returned to the user directly, making it a blind vulnerability.

The application executes a background feedback utility containing the user-supplied email:

mail_feedback_utility.sh "<name>" "<email>"

By injecting command concatenation syntax, an attacker can redirect command output to a file in a web-accessible directory.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to the 'Submit feedback' form page.
2. Enter standard details and click submit.
3. Intercept the request using Burp Suite.
4. Locate the email parameter.
5. Modify the value to: ||whoami > /var/www/images/output.txt||
6. Forward the request to execute the command.
7. Request the output file via the browser: /image?filename=output.txt
8. Observe the command output displayed in the response.

## <span style="color:#2b6cb0;">Proof of Concept</span>
Generated link: https://0a19003c045b2b62809bd0800086001d.web-security-academy.net/

There is a functionality for submitting feedback:



![img](images/Lab_04_Command_Injection_Redirection/2.png)

And the images are retrieved with a GET request:



![img](images/Lab_04_Command_Injection_Redirection/3.png)

We need to execute:

```
whoami > /var/www/images/whoami.txt
```

I sent the POST request to intruder and set 3 fields to attack in Sniper mode:



![img](images/Lab_04_Command_Injection_Redirection/4.png)

Then I added 3 payloads:



![img](images/Lab_04_Command_Injection_Redirection/5.png)

When we add payloads to the field subject the website returns an error:



![img](images/Lab_04_Command_Injection_Redirection/6.png)

We get the username “peter-5fYwD0” after a GET to "/image?filename=whoami.txt", so the intruder attack worked:



![img](images/Lab_04_Command_Injection_Redirection/7.png)



![img](images/Lab_04_Command_Injection_Redirection/8.png)


## <span style="color:#2b6cb0;">Impact</span>
• Remote Code Execution (RCE) on the server.
• Exposure of administrative configurations and local files.
• Ability to write files to the webroot.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Do not pass user input directly to system command calls.
2. Sanitize email parameters strictly using standard patterns.
3. Restrict directory write permissions for web servers.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 8.2 (High)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Access to command output files via HTTP)
Integrity Impact: High (Ability to write arbitrary files to the webroot)
Availability Impact: None (No immediate service denial targeted)
