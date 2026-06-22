# <span style="color:#1a365d;">Title: SQL Injection in Product Category Filter Allowing Retrieval of Hidden Data</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to SQL Injection in the product category filter parameter. User-supplied input is incorporated directly into a backend SQL query without proper validation or parameterization.

The application executes the following query when a category is selected:

SELECT * FROM products WHERE category = 'Gifts' AND released = 1

By injecting SQL syntax into the category parameter, an attacker can modify the logic of the query and retrieve products that are not intended to be visible to users, including unreleased products.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Navigate to the product listing page.
2. Select any product category.
3. Intercept the request using Burp Suite.
4. Locate the category parameter.
5. Modify the parameter value to: ' OR 1=1--
6. Forward the modified request.
7. Observe that the response now displays products from all categories, including unreleased products.

## <span style="color:#2b6cb0;">Proof of Concept</span>
When the buttons are clicked it is filtered by category:



![img](images/Lab_01_SQLi_Hidden_Data/1.png)

This is done with a GET request:



![img](images/Lab_01_SQLi_Hidden_Data/2.png)

Using the following payload we get 4 items instead of only 3, because it shows both the released and the hidden one:

```
/filter?category=Gifts'-- 
```



![img](images/Lab_01_SQLi_Hidden_Data/3.png)

To show all values we add OR 1=1 to display all categories:

```
/filter?category=Gifts'+OR+1=1--
```



![img](images/Lab_01_SQLi_Hidden_Data/4.png)


## <span style="color:#2b6cb0;">Impact</span>
• Unauthorized access to sensitive information.
• Exposure of unreleased or restricted products.
• Potential disclosure of business-sensitive data.
• May serve as an entry point for more advanced SQL Injection attacks.
• Loss of confidentiality and trust in the application.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Use parameterized queries (prepared statements) for all database interactions.
2. Implement strict server-side input validation.
3. Apply the principle of least privilege to database accounts.
4. Implement secure coding practices and regular code reviews.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 5.3 (Medium)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: Low (Unauthorized access to hidden product data)
Integrity Impact: None (No modification of data)
Availability Impact: None (No service disruption observed)
