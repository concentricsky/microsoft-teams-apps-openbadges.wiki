### Prerequisites

To begin, you will need:

- User account to sign in to Badgr. Choose one of the available regions: [US](https://badgr.com/signup), [Canada](https://ca.badgr.com/signup), [Australia](https://au.badgr.com/signup), or [EU/Ireland](https://eu.badgr.com/signup) and remember your selection.  

- An Azure subscription where you can create the following kinds of resources:
- App service
- App service plan
- Bot channels registration
- Azure Key Vault
- Application Insights
- A copy of the Badgr app GitHub repo [URL](https://github.com/OfficeDev/microsoft-teams-apps-openbadge)


## Step 1 : Set up Badgr registration

1. User account to sign in [US Server Badgr website](https://badgr.com/)  

    - If this is the first time you are setting up an account in Badgr, then please Sign up with your preferred region.
    - Sign in to Badgr with the account you created above.
    - Please note which server location you are using:
        - US - https://badgr.com (API at api.badgr.io)
        - AU - https://au.badgr.com (API at api.au.badgr.io)
        - EU - https://eu.badgr.com (API at api.eu.badgr.io)
        - CA - https://ca.badgr.com (API at api.ca.badgr.io)
1. After successful sign in, please go to the [Issuers](https://badgr.com/issuers) menu and add Create new issuer. For more help, please [refer](https://support.badgr.com/portal/kb/articles/creating-an-issuer-and-ba)
    - Please add details in Issuer form
        - Name (for e.g. Fabrikam University). Please make sure that the issuer name is not used before to avoid unwanted conflicts. 
        - Website URL (for e.g. http://fabrikam.com/ )
        - Contact Email - please select the same email account you have signed up
        - Description - Add your group description 
        - Please read the policy and click Create Issuer 
    - Please note the name of Issuer as it will be used in step 3 section 6
1. We recommend to [create few badges](https://support.badgr.com/portal/kb/articles/creating-badges-as-an-issuer-in-badgr) after this step. These badges will be available for all users in your company once they sign in via Open Badges teams application. 
    - _tip_: Decide a few badges that you would like to allow team members to award to each other. Upload badge images that match your brand and program instead of random images.
1. Client id and client secret from Badgr (Needed in Step 4)
    - To get client id and client secret, please send email to Badgr support team with following details 
        - Mail address: support@badgr.com
        - Subject: <your comapny name> : Client id and secret for Open Badges Microsoft Teams app
        - Body: Please make sure to add below information in email
            - Badgr account email - (Your Badgr account email)
            - Badgr account server location (US, CA, EU, AU) from step 1.1
            - Redirect URL - `https://token.botframework.com/.auth/web/redirect`
            - Website URL - `https://open-badges-{yourcompanyname}.azurewebsites.net` (please make sure to use the same URL you are planning for deployment and remove the `{}` symbols)
            - Service name (required, for example "Fabrikam University Professional Development")
            - Application logo (optional, will use MS Teams logo if none provided)
            - Privacy policy URL of your organization (required for step 5.2 even if not functional yet)
            - Terms of service URL of your organization (required for step 5.2 even if not functional yet)
    - Badgr support team will revert back within 2-3 business day with link to access client id and secret via Owncloud secure file share.
    - Please copy and save the client id and secret as it will be used while setting up the authentication in steps 4.4.iii and 4.4.iv

By this time, you should have following details : 
- User account email and password of Issuer owner in Badgr
- Issuer name within Badgr


## Step 2: Register Azure Active Directory applications

1. Open the Azure Active Directory panel in the Azure portal. If you are not in the correct tenant, click Switch directory to switch to the correct tenant. (For instruction on creating a tenant, see Access the portal and create a tenant.)  

1. Open the App registrations panel.
1. In the App registrations panel, click New registration.
1. Fill in the required fields and create the app registration.
    - Name your application - if you are following the template for a default deployment, we recommend "Open Badges".
    - Select the Supported account type as Accounts in any organizational directory.  
[[Images/RegistrationPage.PNG| Azure AD registration page]]
    - For the Redirect URI
        - Select Web
        - Set the URL to https://token.botframework.com/.auth/web/redirect.
        - Click Register
    - Once it is created, Azure displays the Overview page for the app.
    - Record the Application (client) ID value. You will use this value later as the Client ID when you register your Microsoft Azure Active Directory application with your bot.
        - Also record the Directory (tenant) ID value. You will also use this to register this application with your bot (Step 3.6.iii)  
[[/Images/OverviewPage.PNG|Registration overview page]]
1. In the navigation pane, click Certificates & secrets to create a secret for your application.
    - Under Client secrets, click New client secret.
    - Add a description to identify this secret from others you might need to create for this app, such as bot login.
    - Set Expires to Never
    - Click Add
    - Before leaving this page, record the secret. You will use this value later as the Client secret when you register your Microsoft Azure Active Directory application with your bot. Application Secret = Bot Client Secret (Step 3.6.ii).

You now have an application registered in Microsoft Azure Active Directory.


## Step 3: Deploy to your Azure subscription

1. Click on the "Deploy to Azure" button below.  
[![Deploy to Azure](https://camo.githubusercontent.com/8305b5cc13691600fbda2c857999c4153bee5e43/68747470733a2f2f617a7572656465706c6f792e6e65742f6465706c6f79627574746f6e2e706e67)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FOfficeDev%2Fmicrosoft-teams-apps-openbadges%2Fmaster%2FDeployment%2Fazuredeploy.json)  

1. When prompted, log in to your Azure subscription.
1. Azure will create a "Custom deployment" based on the ARM template and ask you to fill in the template parameters.
1. Select a subscription and resource group.
    - We recommend creating a new resource group.
    - The resource group location MUST be in a data center that supports: Application Insights; Key Vault. For an up-to-date list, click [here](https://azure.microsoft.com/en-us/global-infrastructure/services/?products=functions,cognitive-services,search,monitor), and select a region where the following services are available:
    - Application Insights
    - Key Vault
1. Enter a "Base Resource Name", which the template uses to generate names for the other resources. (no spaces)
    - The app service name [Base Resource Name] must be available. For example, if you select Open Badges as the base name, the name Open Badges must be available (not taken); otherwise, the deployment will fail with a Conflict error.
    - Remember the base resource name that you selected. We will need it later.
1. Fill in the various IDs in the template. Make sure that the values are copied as-is, with no extra spaces. The template checks that GUID are exactly 36 characters.
    1. **Bot client ID**: The application (client) ID of the Microsoft Teams bot app
    1. **Bot client secret**: The client secret of the Microsoft Teams bot app
    1. **Tenant ID**: Tenant ID where application is hosted (from step 2)
    1. **Badge provider base URL**:
        - US - https://api.badgr.io
        - AU - https://api.au.badgr.io
        - EU - https://api.eu.badgr.io
        - CA - https://api.ca.badgr.io
    1. **Issuer entity name**: User need to provide Issuer group entity name (created in Step 1)
    1. **Superuser  username**: User need to provide issuer group owners user id (Owner account used in Step 1)
    1. **Superuser Password**: User need to provide issuer group owners password (Owner account password used in Step 1)
1. If you wish to change the app name, description, and icon from the defaults, modify the corresponding template parameters.
1. Agree to the Azure terms and conditions by clicking on the check box "I agree to the terms and conditions stated above" located at the bottom of the page.
1. Click on "Purchase" to start the deployment.
1. Wait for the deployment to finish. You can check the progress of the deployment from the "Notifications" pane of the Azure Portal. It can take up to 20 minutes for the deployment to finish.
1. Once the deployment has finished, you would be directed to a page that has the following fields:
    - BotId - This is the Microsoft Application ID for the Open Badges.
    - AppDomain - This is the base domain for the Open Badges.


## Step 4: Set up authentication for bot

1. Note the name of the bot that you deployed, which is [BaseResourceName].  

1. Go to azure portal [here](https://portal.azure.com/) and search for your bot.
1. Click on the bot in the application list. Under "Settings", click on "Add Setting".
1. Fill in the form as follows:
    1. For Name, enter "BadgrAuth". You'll use it in your bot code.
    1. For Service Provider, select Generic Oauth 2. 
    1. For Client ID, enter the application (client) ID that Badgr team has provided from step 1.4.
    1. For Client secret, enter the secret that you have received from Badgr team from step 1.4.
    1. For Authorization URL, use https://badgr.io/auth/oauth2/authorize (US Server ONLY)
        - AU - https://au.badgr.com/auth/oauth2/authorize. 
        - EU - https://eu.badgr.com/auth/oauth2/authorize. 
        - CA - https://ca.badgr.com/auth/oauth2/authorize. 
        - **NOTE:** Only use this if you are using the free version of Badgr. If you are a paying customer subscribed to Badgr Pro, please use the production domain provided during implementation. Example URL https://www.{company name}.badgr.com/auth/oauth2/authorize. If your organization has a custom domain, add “/auth/oauth2/authorize” to the end of it.
    1. For Token URL, use https://api.badgr.io/o/token (US Server ONLY)
        - AU - https://api.au.badgr.io/o/token
        - EU - https://api.eu.badgr.io/o/token
        - CA - https://api.ca.badgr.io/o/token
    1. For Refresh URL, use https://api.badgr.io/o/token (US Server ONLY)
        - AU - https://api.au.badgr.io/o/token
        - EU - https://api.eu.badgr.io/o/token
        - CA - https://api.ca.badgr.io/o/token
    1. For Scopes, enter the names of the permission you chose from application registration: rw:backpack rw:profile rw:issuer
1. Click Save.


## Step 5: Create the Teams app packages

Create Teams app package:
1. Open the Manifest\manifest.json file in a text editor.  

1. Change the placeholder fields in the manifest to values appropriate for your organization.
    - developer.name ([What's this?](https://docs.microsoft.com/en-us/microsoftteams/platform/resources/schema/manifest-schema#developer))
    - developer.websiteUrl 
    - developer.privacyUrl
    - developer.termsOfUseUrl
1. Change the `<<botId>>` placeholder to your Azure Active Directory application's ID from step 3.11. This is the same GUID that you entered in the template under "Bot Client ID".
1. In the "validDomains" section, replace the `<<appDomain>>` with your bot App Service's domain. This will be [BaseResourceName].azurewebsites.net. For example if you chose "contosoBadgr" as the base name, change the placeholder to contosoBadgr.azurewebsites.net.  
[[/Images/Manifest.PNG|Teams manifest folder]]
1. Create a ZIP package with the manifest.json,color.png, and outline.png. The two image files are the icons for your app in Teams. If the names of the .png files differ, be sure to update the file names to match in the manifest file.
    - Name this package OpenBadges.zip.
    - Make sure that the 3 files are the _top level_ of the ZIP package, with no nested folders.


## Step 6: Run the apps in Microsoft Teams

1. If your tenant has sideloading apps enabled, you can install your app by following the instructions [here](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/apps/apps-upload#load-your-package-into-teams)  

1. You can also upload it to your tenant's app catalog, so that it can be available for everyone in your tenant to install. See [here](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams)
1. Install the end-user app (the OpenBadges.zip package) to your users.


# Troubleshooting

Please see our [Troubleshooting](https://github.com/OfficeDev/microsoft-teams-apps-openbadges/wiki/Troubleshooting) page.