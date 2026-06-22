# <span style="color:#1a365d;">Title: OS Command Injection in Stock Check Allowing Arbitrary Command Execution</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to OS Command Injection in the stock checker utility. User-supplied input is directly concatenated into a system shell command execution block on the server without proper validation or filtering.

The application executes the following shell command when checking stock:

stock_check_utility.sh <productId> <storeId>

By injecting shell metacharacters (e.g. | or ;) into the parameters, an attacker can terminate the stock checker command and execute arbitrary operating system commands.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to a product listing page and click 'Check stock'.
2. Intercept the request using Burp Suite.
3. Locate the storeId parameter in the POST body.
4. Modify the parameter value to: 1|whoami
5. Forward the modified request.
6. Observe the response containing the username of the account executing the command on the system.

## <span style="color:#2b6cb0;">Proof of Concept</span>
![img](images/Lab_03_Command_Injection_Simple/2.png)
![img](images/Lab_03_Command_Injection_Simple/3.png)


```
POST /product/stock HTTP/2
...

productId=1&storeId=1;whoami
```



![img](images/Lab_03_Command_Injection_Simple/4.png)


## <span style="color:#2b6cb0;">Impact</span>
• Complete Remote Code Execution (RCE) on the server.
• Exposure of system environment variables and internal configurations.
• Potential for lateral movement within the target subnet.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Avoid executing shell commands directly using user inputs.
2. Use built-in programming language APIs for checking stock rather than shell scripts.
3. Implement strict whitelist input validation (e.g., allow integers only).


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Access to all server files and configuration)
Integrity Impact: High (Can write files or modify system scripts)
Availability Impact: High (Can shut down services or delete system files)
