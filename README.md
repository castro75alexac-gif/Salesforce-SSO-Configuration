# Salesforce SSO Login Configuration
This lab demonstrates hands-on experience with **Identity and Access Management (IAM)** in **Azure Entra ID**, focusing on **Single Sign-On (SSO)** using **SAML** and **OAuth**.
## Lab Objective
- Add Salesforce in Entra ID
- Configure SAML-based SSO for Salesforce application
- Sign in Salesforce using SSO login
## Pre-Requisites
- Salesforce account
- Entra P2 Subscription
## Steps Completed
1. To start you will need to get the **URL or ID from Salesforce**
2. It’s located under **My Domain Settings** 
3. Add Pic Here
4. In **Entra ID**, Go to **Enterprise Applications**
5. Click on **New Applications**
6. Add Pic Here
7. Search for **Salesforce**, and click it
8. Hit **Create** Button 
9. Add Pic Here
10. Go back to **Enterprise Applications** home page
11. Go to **All Applications** under the Manage tab
12. Click on **Salesforce**
13. Go to **Single sign on** under Manage Tab
14. Add PIC here
15. Click **SAML** 
16. Under Basic SAML Configuration add **URL or ID from Salesforce** in the following
    1. Identifier ID
    2. Reply URL
    3. Sign on URL
17. Add Pic Here
18. Scroll down to **SAML Certifications**
19. Download **Certificate (Raw) & Federation Metadata XML**
20. Scroll Down to **Set Up Salesforce** and copy **Logout URL**
21. Add Pic Here
22. Go to your Salesforce, and configure the **Single Sign On Settings**
    1. **Enable SAML** 
    2. Upload the **Metadata XML Download**  
    3. Add a name for these settings
    4. Upload the **Cetificate (Raw) Download**
    5. Under **Service Provider Initiated Request Binding** click HTTP Post
    6. Do the same for **Single Logout Request Binding**
    7. Last, paste the **Logout URL**
    8. And Save your Settings
23. Go back to **Entra ID** portal
24. Scroll down to **Test Single sign-on with salesforce**
25. Then click **Test Sign in**
26. Add Pic Here
27. Click on **Log in with SSO** (The SSO name put Under name in Salesforce)
28. You should be logged in your Salesforce page
## Conclusion
In this lab I demonstrated how to add an app on the Entra ID portal, and how to configure SSO login. 
