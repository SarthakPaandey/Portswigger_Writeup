# <span style="color:#1a365d;">Title: JWT Authentication Bypass via Unverified Cryptographic Signature</span>

## <span style="color:#2b6cb0;">Description</span>
The application is vulnerable to authentication bypass because the backend server parses JWT session cookies but fails to verify their cryptographic signatures. An attacker can modify claims (such as changing the user to administrator) and submit the modified token. The server will trust the values without verification.

## <span style="color:#2b6cb0;">Steps to Exploit</span>
1. Log in to the application and capture a request containing the session cookie.
2. Send the request to Burp Repeater.
3. Decode the JWT session cookie.
4. Modify the sub or username claim in the payload to: administrator
5. Base64URL-encode the modified payload.
6. Replace the session cookie JWT payload segment, leaving the signature block unchanged.
7. Forward the request to access the admin console.

## <span style="color:#2b6cb0;">Proof of Concept</span>
After logging in we are assigned a JWT:



![img](images/Lab_15_JWT_Unverified_Signature/2.png)


We can change this JWT in the JSON Web Token extension panel:



![img](images/Lab_15_JWT_Unverified_Signature/3.png)


Getting the JWT:

```
eyJraWQiOiI0MTZkMDg2Yy00MDdhLTRiYzQtODhhMy00MzAyZTUzMTk1ZTgiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJwb3J0c3dpZ2dlciIsInN1YiI6ImFkbWluaXN0cmF0b3IiLCJleHAiOjE2ODM3ODg2MzR9.qmaz_uqHRR06JTx5vtenCveTPOtzi3mG0X1WMJhnKV3AmzlI3Pjceo3Lldu2oLHcP9SEblyJxJJ5hIO3VVAKzWsWGjNw4aN1vZCBhxzcY-MgxuspBc3XpS1_oMeenFcfEn0I4Jlob_YMrZVqQbdp8i1w_SpYLkMOkDaLlgPZk3TwZa1U005YBhHjQrItMBYWRtQDnP4rYnHkTsgwmWRu8RMCirq9-SS9gczbr2YEENZuPrxWphbYwCSMtivcysFOKXEzCvO7juIKqAfE_WmB6qx41I8Wny-qlkbeU3-9VXyIM8iC6opD6wlUiI9S328bjXN_ZFWsuRdaDVyvE4gRXw
```

Then I changed the “Location” header to “/admin”:



![img](images/Lab_15_JWT_Unverified_Signature/4.png)


Getting access to the admin panel:



![img](images/Lab_15_JWT_Unverified_Signature/5.png)


## <span style="color:#2b6cb0;">Impact</span>
• Privilege escalation to administrative accounts.
• Hijacking of other user sessions.

## <span style="color:#2b6cb0;">Mitigation / Remediation</span>
1. Configure the JWT parser to strictly verify the signature using a secure key.
2. Do not accept unsigned or unverified tokens.


## <span style="color:#2b6cb0;">CVSS Score</span>
CVSS v3.1 Score: 9.8 (Critical)
Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

## <span style="color:#2b6cb0;">CVSS Justification</span>
Attack Vector: Network (Exploitable remotely through a web request)
Attack Complexity: Low (No special conditions required)
Privileges Required: None (Attacker does not need Authentication)
User Interaction: None (No user action required)
Scope: Unchanged (Impact remains within the application)
Confidentiality Impact: High (Full access to all data)
Integrity Impact: High (Can modify configurations and user data)
Availability Impact: High (Can delete records or crash applications)
