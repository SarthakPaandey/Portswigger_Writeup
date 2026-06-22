# <span style="color:#1a365d;">Title: Business Logic Bypass via Client-Controlled Price Parameter Trust</span>

## <span style="color:#2b6cb0;">Description</span>
The application's shopping cart module is vulnerable to price manipulation because it trusts the product price parameter sent from the client-side cart request. An attacker can modify the price parameter to add any product to their basket at an arbitrary price.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to the product page.
2. Intercept the 'Add to cart' POST request (POST /cart).
3. Locate the price parameter.
4. Change the value from 133700 to 1.
5. Forward the request.
6. Navigate to the basket page and place the order to purchase the jacket for $0.01.

## <span style="color:#2b6cb0;">Proof of Concept</span>
When the product is added to the cart, it is possible to change the price parameter:

```
POST /cart HTTP/2
...

productId=1&redir=PRODUCT&quantity=1&price=133700
```



![img](images/Lab_21_Business_Logic_Client_Controls/2.png)


Changing the price to “1337” the price is 13,37 and we can purchase it:



![img](images/Lab_21_Business_Logic_Client_Controls/3.png)


## <span style="color:#2b6cb0;">Impact</span>
• Financial loss through arbitrary price overrides.
• Tampering with billing and invoice systems.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Retrieve and validate product prices on the server side using database records.
2. Do not pass product prices in user-modifiable client requests.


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
Integrity Impact: High (Tampering with checkout prices)
Availability Impact: None (No availability impact)
