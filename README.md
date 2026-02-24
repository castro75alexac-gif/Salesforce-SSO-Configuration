# Salesforce SSO Login Configuration
This lab demonstrates hands-on experience with **Identity and Access Management (IAM)** in **Azure Entra ID**, focusing on **Single Sign-On (SSO)** using **SAML**.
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

<img width="1536" height="849" alt="pic 1" src="https://github.com/user-attachments/assets/e6b4fa2a-964b-411d-9169-8e468074d725" />

4. In **Entra ID**, Go to **Enterprise Applications**
5. Click on **New Applications**

<img width="1536" height="797" alt="pic 2" src="https://github.com/user-attachments/assets/f0042499-975e-4f1a-8800-0fad17dd8506" />

7. Search for **Salesforce**, and click it
8. Hit **Create** Button 

<img width="1536" height="794" alt="Pic 3" src="https://github.com/user-attachments/assets/ba4fc0d5-8cd2-4980-903a-5c44b659dfde" />

10. Go back to **Enterprise Applications** home page
11. Go to **All Applications** under the Manage tab
12. Click on **Salesforce**
13. Go to **Single sign on** under Manage Tab

<img width="1536" height="808" alt="Pic 4" src="https://github.com/user-attachments/assets/169a6a27-aa50-458c-9769-06b95b522db2" />

15. Click **SAML** 
16. Under Basic SAML Configuration add **URL or ID from Salesforce** in the following
    1. Identifier ID
    2. Reply URL
    3. Sign on URL

<img width="1533" height="806" alt="Pic 5" src="https://github.com/user-attachments/assets/ed6a1985-ec9f-438c-8acc-6a5819a89610" />

18. Scroll down to **SAML Certifications**
19. Download **Certificate (Raw) & Federation Metadata XML**
20. Scroll Down to **Set Up Salesforce** and copy **Logout URL**

<img width="1536" height="807" alt="Pic 6" src="https://github.com/user-attachments/assets/31593437-63ce-48f1-a82f-27a61eb25708" />

22. Go to your Salesforce, and configure the **Single Sign On Settings**
    1. **Enable SAML**
   
    <img width="1536" height="861" alt="Pic 7" src="https://github.com/user-attachments/assets/34453d49-96d3-4084-8b5e-7b6db66e410e" />

    3. Upload the **Metadata XML Download**  
    4. Add a name for these settings
    5. Upload the **Cetificate (Raw) Download**
    6. Under **Service Provider Initiated Request Binding** click HTTP Post
    7. Do the same for **Single Logout Request Binding**
    8. Last, paste the **Logout URL**
    9. And Save your Settings
23. Go back to **Entra ID** portal
24. Scroll down to **Test Single sign-on with salesforce**
25. Then click **Test Sign in**

<img width="1536" height="808" alt="pic 8" src="https://github.com/user-attachments/assets/cc9d666d-50b1-4c1f-94ac-c204c55a205e" />

27. Click on **Log in with SSO** (The SSO name put Under name in Salesforce)
28. You should be logged in your Salesforce page
## Conclusion
In this lab I demonstrated how to add an app on the Entra ID portal, and how to configure SSO login. 
