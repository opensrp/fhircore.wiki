# Configure Quest

To configure an app in Quest, you’ll need to make some changes to different configuration files. As a prerequisite you’ll need to do the following:

- Authored questionnaires
- Create a user with a  publisher ID on Keycloak. (User name, User ID and User role)
- Update app configurations and workflows
- Update views

### Steps to configure:

Clone the [FHIR Core repo](https://github.com/opensrp/fhircore). You can get to learn more on FHIR Core architecture [here](https://github.com/opensrp/fhircore/tree/main/android)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8e5ef765-9a9f-4755-bd34-0066b1445b28/Untitled.png)

If you would like to log into remote servers and authenticate against remote FHIR APIs, you will need Keycloak credentials. For this, add the following properties to `~/local.properties`

`OAUTH_BASE_URL=https://keycloak-stage.smartregister.org/auth/realms/FHIR_Android/
OAUTH_CIENT_ID=fhir-core-client
OAUTH_CLIENT_SECRET=xxxxxx
OAUTH_SCOPE=openid
FHIR_BASE_URL=https://fhir.labs.smartregister.org/fhir/`

Go to Quest application. Currently running as its own individual application. Under this, we have all the configuration files required to set up a new config.

1. Add your application configs under `src/main/assets/configurations/app/application_configurations.json`

```json
{
  "appId": "**", // Id of the application
  "classification": "***", // This the type of app (runtime or application)
  "theme": "***",
  "languages": ["en", "sw"],
  "applicationName": "**", // This will be name that will be shown
  "appLogoIconResourceFile": "***" //If you have a custom logo
}
```

1. Add application workflow under `src/main/assets/configurations/app/application_workflow.json`
    
    Here we have the opportunity to add all the workflows associated with the application such as registration, login, patient register, patient details, pin login etc. 
    
2. Add view configurations under `src/main/assets/configurations/view/data_details_list_view_configurations.json`. This will allow you to edit different views (details_view, login_view, data_view, register_view etc.). 

Below is a snapshot of how to edit the details data view.

```json
{
  "appId": "**",
  "classification": "patient_details_view",
  "contentTitle": "Responses",
  "dynamicRows": [],
  "questionnaireFilter": {
    "key": "context",
    "code": "***", //Same as the one on the questionnaire
    "system": "***" //Same as the one on the questionnaire
  }
}
```