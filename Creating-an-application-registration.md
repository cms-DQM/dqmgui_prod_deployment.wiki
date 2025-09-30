> [!NOTE]
> This procedure is optional and is only needed if you want your DQMGUI to have URL-shortening capabilities.

## Procedure

1. Navigate to [CERN's Application Portal](https://application-portal.web.cern.ch/).
1. Click on `Add an application`

   ![alt text](img/add_an_application_btn.png)

1. Fill out the form that appears, by providing:

   1. The `Application Identifier` (this acts like an identifier for your application and can be any compatible string).
   1. The `Name`, which can be a more verbose name of your application.

   ![alt text](img/add_an_application_menu.png)

   Then, click on `Next step: SSO registration`

1. Fill the next form as by:

   1. Selecting `OIDC` as the protocol.
   1. Entering a `Redirect URI(s)`: you can add the URL to your DQMGUI, though it does not really play a role.
   1. Entering a `Base URL`: Same as `Redirect URI(s)`, it does not really play a role.
   1. Clicking on `My application will need to get tokens using its own client ID and secret`.

   ![alt text](img/new_sso_registration.png)

And click on `Submit`.

You should be given a `Client ID` and a `Client Secret`. Store those safely!
