# SAML POC

This is a proof-of-concept application to demonstrate SAML-based authentication using Node.js, Express, and `passport-saml`.

## Prerequisites

- Node.js
- An Identity Provider (IdP) that supports SAML 2.0 (e.g., Okta, Auth0, Azure AD, ADFS).

## Installation

1.  Clone the repository.
2.  Install the dependencies:
    ```bash
    npm install
    ```

## Configuration

1.  **Configure the application:**

    - Open the `.env` file. You will fill this in during the next steps.

2.  **Configure your IdP (Okta Example):**
    - **Sign up for a free Okta Developer Account:** Go to [https://developer.okta.com/signup/](https://developer.okta.com/signup/).
    - **Create a SAML Application:**
      - After logging in, navigate to **Applications** > **Applications** in the sidebar.
      - Click **Create App Integration**.
      - Select **SAML 2.0** and click **Next**.
      - Give your app a name (e.g., "SAML POC") and click **Next**.
    - **Configure SAML Settings:**
      - **Single sign on URL:** `http://localhost:3000/login/callback`
      - **Audience URI (SP Entity ID):** `urn:example:saml-poc`
      - **Enable Single Logout:**
        - Check the box for **Enable Single Logout**.
        - **Single Logout URL:** `http://localhost:3000/logout/callback`
        - **SP Issuer:** `urn:example:saml-poc`
      - Click **Next**.
    - **Feedback:** Select "I'm an Okta customer adding an internal app" and click **Finish**.
    - **Get IdP Metadata:**
      - You will be taken to the **Sign On** tab for your new application.
      - Under the **SAML Signing Certificates** section, click the **Actions** dropdown for the active certificate and select **View IdP metadata**. A new browser tab will open with the XML metadata.
      - In this metadata, find the following values and copy them to your `.env` file:
        - `SingleSignOnService` > `Location` URL -> `SSO_ENTRY_POINT`
        - `SingleLogoutService` > `Location` URL -> `SLO_URL`
        - `EntityDescriptor` > `entityID` attribute -> `ISSUER`
        - `X509Certificate` content -> `IDP_CERT`
    - **Format the Certificate in `.env`:**
      - The `IDP_CERT` value needs to be a single line in your `.env` file. Copy the certificate content and wrap it in quotes, replacing newlines with `\n`.
      - Example: `IDP_CERT="-----BEGIN CERTIFICATE-----\nMIIC...etc...\n-----END CERTIFICATE-----"`
    - **Generate SP Signing Certificate:**
      - To enable Single Logout, Okta requires that your application (the SP) signs its logout requests. You need to generate a private key and a public certificate for this purpose.
      - Run the following command in your terminal to generate a key (`sp_key.pem`) and a certificate (`sp_cert.pem`):
        ```bash
        openssl req -x509 -newkey rsa:4096 -keyout sp_key.pem -out sp_cert.pem -nodes -days 365
        ```
      - You will be prompted to fill in information for the certificate. You can enter placeholder values.
    - **Update `.env` with SP Private Key:**
      - Open the newly created `sp_key.pem` file, copy its entire content, and paste it as the value for the `SP_PRIVATE_KEY` variable in your `.env` file.
      - Make sure to format it as a single line with `\n` for newlines, similar to the `IDP_CERT`.
    - **Upload SP Certificate to Okta:**
      - Go back to your SAML application's settings in Okta.
      - Under **General** > **SAML Settings**, click **Edit**.
      - Click **Next** to get to the **Configure SAML** step.
      - In the **Single Logout** section, for **Signature Certificate**, click **Browse** and upload the `sp_cert.pem` file you just generated.
      - Click **Next** and then **Finish**.
    - **Assign Users to the Application:**
      - Go to the **Assignments** tab of your application in Okta.
      - Click **Assign** > **Assign to People**.
      - Assign the application to your user account.

## Running the application

1.  Start the server:
    ```bash
    node app.js
    ```
2.  Open your browser and navigate to `http://localhost:3000`.
3.  Click on "Login with SAML". You will be redirected to your IdP's login page.
4.  After successful authentication, you will be redirected back to the application and see your profile information.

## How it works

1.  The user clicks the "Login" link, which directs them to the `/login` route.
2.  `passport.authenticate('saml', ...)` is called, which redirects the user to the IdP's `entryPoint` (SSO URL).
3.  The user authenticates with the IdP.
4.  The IdP sends a POST request to the `path` specified in the `SamlStrategy` configuration (`/login/callback`), containing the SAML assertion.
5.  The `passport-saml` strategy verifies the SAML assertion using the provided `cert`.
6.  If the assertion is valid, the user is considered authenticated, and the user's profile information (extracted from the assertion) is available in `req.user`.
7.  The user is redirected to the `/profile` page, which displays their information.
