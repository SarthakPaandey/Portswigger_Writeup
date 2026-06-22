# <span style="color:#1a365d;">Title: Server-Side Request Forgery via Stock Check API Targeting localhost</span>

## <span style="color:#2b6cb0;">Description</span>
The stock checker parameter accepts absolute URLs and issues HTTP requests to remote APIs on behalf of the server. Because the destination is not restricted, an attacker can specify local loopback addresses (such as http://localhost/admin) to access restricted administration endpoints and delete users.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to a product page and click 'Check stock'.
2. Intercept the request and locate the stockApi parameter.
3. Change the parameter to: http://localhost/admin/delete?username=carlos
4. Forward the request.
5. Verify the user is successfully deleted.

## <span style="color:#2b6cb0;">Proof of Concept</span>
There is a button to check the stock:



![img](images/Lab_23_SSRF_Local_Server/2.png)


It generates this POST request:



![img](images/Lab_23_SSRF_Local_Server/3.png)


The stockApi parameter contains the url “http://stock.weliketoshop.net:8080/product/stock/check?productId=1&storeId=1”, and we can tryo to change it to other url:



![img](images/Lab_23_SSRF_Local_Server/4.png)


For example we can check the content of the /admin page:

```
POST /product/stock HTTP/2
...

stockApi=http://localhost/admin
```



![img](images/Lab_23_SSRF_Local_Server/5.png)

From the source code we find using a GET request we can delete a user:



![img](images/Lab_23_SSRF_Local_Server/6.png)


So we can delete “carlos” with this payload:

```
POST /product/stock HTTP/2
...

stockApi=http://localhost/admin/delete?username=carlos
```



![img](images/Lab_23_SSRF_Local_Server/7.png)


## <span style="color:#2b6cb0;">Impact</span>
• Access to local administrative services and networks.
• Ability to modify application state or delete accounts without authentication.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Implement a whitelist of approved URL domains or paths for the stock checker API.
2. Restrict internal admin consoles from accepting requests without authentication, even if they originate from loopback addresses.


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
Integrity Impact: High (Can delete accounts and edit system state)
Availability Impact: None (No availability impact)
