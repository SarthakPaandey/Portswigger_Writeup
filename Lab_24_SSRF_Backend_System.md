# <span style="color:#1a365d;">Title: Server-Side Request Forgery via Stock Check API Targeting Backend Subnet</span>

## <span style="color:#2b6cb0;">Description</span>
The stock checker parameter accepts arbitrary absolute URLs. An attacker can abuse this parameter to perform port scans and HTTP requests targeting other systems on the internal backend network subnet (e.g. 192.168.0.0/24), enabling access to internal administration ports to delete users.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Trigger a 'Check stock' request and intercept it.
2. Send the request to Burp Intruder.
3. Configure the payload position on the last octet of the IP address inside the stockApi parameter: stockApi=http://192.168.0.§1§:8080/admin
4. Configure Payload Type to Numbers, ranging from 1 to 255, with a step of 1.
5. Run the attack and locate the IP address returning status 200 OK (e.g., 192.168.0.124).
6. Send a request to that IP via Repeater to execute the user deletion: stockApi=http://192.168.0.124:8080/admin/delete?username=carlos
7. Confirm that the user Carlos is deleted.

## <span style="color:#2b6cb0;">Proof of Concept</span>
Generated link: https://0aac00f403f0604981937fdd00f60012.web-security-academy.net/

POST request to check stock:



![img](images/Lab_24_SSRF_Backend_System/1.png)


Intruder:



![img](images/Lab_24_SSRF_Backend_System/2.png)


.169 contains admin panel:



![img](images/Lab_24_SSRF_Backend_System/3.png)


It seems it is possible to delete users with a GET request from the response:



![img](images/Lab_24_SSRF_Backend_System/4.png)


We will add this to the request:



![img](images/Lab_24_SSRF_Backend_System/5.png)


```
POST /product/stock HTTP/2
...
stockApi=http%3A%2F%2F192.168.0.169%3A8080%2Fadmin/delete?username=carlos
```


## <span style="color:#2b6cb0;">Impact</span>
• Port scanning and service mapping of internal subnets.
• Unauthorized access to restricted backend administrative utilities.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Enforce a strict whitelist of permitted host destinations for backend HTTP queries.
2. Require authentication checks for internal services rather than trusting network source addresses.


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
Integrity Impact: High (Unauthorized administrative actions on internal systems)
Availability Impact: None (No availability impact)
