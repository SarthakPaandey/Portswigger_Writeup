# <span style="color:#1a365d;">Title: Mass Assignment Vulnerability Allowing Unauthorized Order Discount Injection</span>

## <span style="color:#2b6cb0;">Description</span>
The checkout API endpoint is vulnerable to mass assignment because it binds incoming JSON fields directly to internal order models. An attacker can examine the schema returned by GET checkout requests, find hidden fields (e.g., chosen_discount), and inject them into their POST request to apply a 100% discount.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Log in and add the 'Lightweight l33t Leather Jacket' to the basket.
2. View the basket and intercept the GET /api/checkout request.
3. Observe the response schema, noting the presence of 'chosen_discount': {'percentage': 0}.
4. Modify the checkout submission POST request (POST /api/checkout).
5. Insert the chosen_discount JSON object into the request body: 'chosen_discount': {'percentage': 100}.
6. Forward the request to complete the purchase at no cost.

## <span style="color:#2b6cb0;">Proof of Concept</span>
Below is the screenshot confirming the successful exploitation and completion of the lab:

![Completed Lab](images/Lab_20_API_Mass_Assignment/1.png)


## <span style="color:#2b6cb0;">Impact</span>
• Bypassing pricing checks (purchasing items for free).
• Unauthorized modification of checkout details.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Restrict models by using data transfer objects (DTOs) with whitelisted attributes.
2. Disable automatic parameter mapping.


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
Integrity Impact: High (Manipulates checkout price details)
Availability Impact: None (No availability impact)
