# Salesforce SSO Login Configuration
This lab demonstrates hands-on experience in **Identity and Access Management (IAM)** with **Azure Entra ID**, focusing on **Single Sign-On (SSO)** using **SAML**.
## Lab Objective
- Add Salesforce in Entra ID
- Configure SAML-based SSO for Salesforce application
- Sign in Salesforce using SSO login
## Pre-Requisites
- Salesforce account
- Entra ID P2 Subscription
## Steps Completed
1. To start you will need to get the **URL or ID from Salesforce**
2. It’s located under **My Domain Settings**

<img width="1536" height="849" alt="pic 1" src="https://github.com/user-attachments/assets/e6b4fa2a-964b-411d-9169-8e468074d725" />

3. Then go to **Entra Admin Center**, under **Entra ID** go to **Enterprise Apps**
4. Click on **New Application**

<img width="1536" height="797" alt="pic 2" src="https://github.com/user-attachments/assets/f0042499-975e-4f1a-8800-0fad17dd8506" />

5. Search for **Salesforce**, and click it
6. Hit **Create** Button on the bottom

<img width="1536" height="794" alt="Pic 3" src="https://github.com/user-attachments/assets/ba4fc0d5-8cd2-4980-903a-5c44b659dfde" />

7. Next click on **Assign users and groups**

<img width="1536" height="811" alt="pic 9" src="https://github.com/user-attachments/assets/feecb0c4-455f-4aa1-940c-401ee71af0f6" />

8. Click add User
9. Then select a role

<img width="1536" height="808" alt="pic 10" src="https://github.com/user-attachments/assets/1822a5cf-bd17-4b39-91c9-8a4176577340" />

10. Next click **Assign**
11. Go to **Role and Administrators**
12. Click on **cloud application administrator**

<img width="1536" height="802" alt="pic 11" src="https://github.com/user-attachments/assets/36d0fcbf-0228-4ebc-88ce-603b0352ed60" />

13. Click **add assignments** and add someone as the **Cloud App Admin**
14. Go back to **Enterprise Applications** home page
15. Click on **Salesforce**
16. Go to **Single sign on** under Manage Tab

<img width="1536" height="808" alt="Pic 4" src="https://github.com/user-attachments/assets/169a6a27-aa50-458c-9769-06b95b522db2" />

17. Click **SAML** 
18. Under Basic SAML Configuration add **URL or ID from Salesforce** (From Step 1) in the following
    1. Identifier ID
    2. Reply URL
    3. Sign on URL

<img width="1533" height="806" alt="Pic 5" src="https://github.com/user-attachments/assets/ed6a1985-ec9f-438c-8acc-6a5819a89610" />

19. Then Click **Save**
20. Scroll down to **SAML Certifications**
21. Download **Certificate (Raw) & Federation Metadata XML**
22. Scroll Down to **Set Up Salesforce** and copy **Logout URL**

<img width="1536" height="807" alt="Pic 6" src="https://github.com/user-attachments/assets/31593437-63ce-48f1-a82f-27a61eb25708" />

23. Go to your Salesforce, and configure the **Single Sign On Settings**
    1. Navigate to Single Sign on Settings and click Edit
    2. Click the box **SAML Enabled** then **Save**
   
<img width="1536" height="863" alt="pic 12" src="https://github.com/user-attachments/assets/93516a79-81dc-4200-87aa-6a5765d95290" />

    3. Click new From MetaData File
    4. Upload the **Metadata XML Download**
    5. Then click **Create**
    4. Change the name and API name 
    5. Under **Identity Provider Certificate** Upload the **Cetificate (Raw) Download**
    6. Under **Service Provider Initiated Request Binding** click HTTP Post
    7. Do the same for **Single Logout Request Binding**
    8. Last, paste the **Logout URL** in **Custom Logout URL
    9. And Save your Settings
24. Go back to my Domain Settings

<img width="1536" height="849" alt="pic 1" src="https://github.com/user-attachments/assets/83e95f3e-b78d-4635-961f-1318303af409" />

25. Scroll down to **Authentication Configuration** and click **Edit**
26. Click the box of the name of your SSO settings, then click **Save**
27. Go back to **Entra ID** portal
28. Scroll down to **Test Single sign-on with salesforce**
29. Then click **Test Sign in**

<img width="1536" height="808" alt="pic 8" src="https://github.com/user-attachments/assets/cc9d666d-50b1-4c1f-94ac-c204c55a205e" />

30. Click on **Log in with SSO** (The SSO name put Under name in Salesforce)
And that will take you to your main page on salesforce

<img width="1536" height="853" alt="pic 13" src="https://github.com/user-attachments/assets/e2f22240-96ca-40d0-90ea-d70398aaf1c0" />

## Conclusion
In this lab I demonstrated how to add an app on the Entra ID portal, and how to configure SSO login. 
