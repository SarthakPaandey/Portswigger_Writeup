# <span style="color:#1a365d;">Title: Business Logic Bypass via Negative Cart Quantity Input</span>

## <span style="color:#2b6cb0;">Description</span>
The shopping cart logic fails to validate that quantity values are positive integers. An attacker can submit negative quantities of cheap items to reduce the overall cart total, offset the cost of expensive items, and purchase them at an affordable price.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Add the 'Lightweight l33t Leather Jacket' to the cart.
2. Add a cheap product (e.g. gift card) to the cart and intercept the POST request.
3. Change the quantity parameter of the cheap item to a negative number (e.g. -99).
4. View the cart and confirm the negative balance reduces the overall cart total.
5. Add items to ensure the total is a small positive amount (above zero) that can be paid using store credit.
6. Complete the checkout process.

## <span style="color:#2b6cb0;">Proof of Concept</span>
The POST request generated when the product is added to the cart is:



![img](images/Lab_22_Business_Logic_High_Level/2.png)



We can set the quantity to a negative value but we can not purchase it:



![img](images/Lab_22_Business_Logic_High_Level/2.png)


However we can add the item and then a negative number for other product:



![img](images/Lab_22_Business_Logic_High_Level/3.png)


And the item is purchased:



![img](images/Lab_22_Business_Logic_High_Level/4.png)


## <span style="color:#2b6cb0;">Impact</span>
• Financial fraud and theft of digital/physical products.
• Tampering with invoice and cart metrics.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Enforce validation rules on the server side ensuring item quantity inputs are positive numbers.
2. Implement validation constraints checking that individual cart line items cannot result in negative prices.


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
Integrity Impact: High (Manipulates the shopping cart state and checkout pricing)
Availability Impact: None (No availability impact)
