# <span style="color:#1a365d;">Title: Username Enumeration via Different Responses in Login Panel</span>

## <span style="color:#2b6cb0;">Description</span>
The application's login portal is vulnerable to username enumeration because it returns different error messages depending on whether the username exists in the system. An attacker can analyze these messages to compile a list of valid user accounts.

Failed Login Error Responses:
- Non-existent User: Invalid username
- Existing User: Incorrect password

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Intercept a login request containing invalid details.
2. Send the request to Burp Intruder.
3. Configure the payload position on the username parameter and use a static password.
4. Load the candidate username list and start the attack.
5. Sort results by length to find the valid username (which returns 'Incorrect password').
6. Update the login credentials with the discovered username and target the password field in Intruder.
7. Brute force using the password list to obtain access.

## <span style="color:#2b6cb0;">Proof of Concept</span>
I send the POST request from the login to Intruder and set the attack type to “Pitchfork” (this was a mistake, to test all usernames and passwords it should be “Cluster bomb”, but it is faster using “Sniper” or “Pitchfork”):



![img](images/Lab_13_Auth_Username_Enumeration/2.png)


Then paste the usernames in the set 1 and passwords in set 2:



![img](images/Lab_13_Auth_Username_Enumeration/3.png)


From the response size we can detect a different response using username “apollo”:



![img](images/Lab_13_Auth_Username_Enumeration/4.png)


With a normal attack setting the username to “apollo” and testing the 100 passwords we get the credentials apollo:batman:



![img](images/Lab_13_Auth_Username_Enumeration/5.png)


## <span style="color:#2b6cb0;">Impact</span>
• Disclosure of registered usernames.
• Increased efficiency for password brute-forcing or credential stuffing.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Return a generic error message for all failed logins: 'Invalid username or password'.
2. Implement rate limiting and temporary account lockout.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 5.3 (Medium)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: Low (Discovery of system usernames)
Integrity Impact: None (No data modification)
Availability Impact: None (No service disruption observed)
