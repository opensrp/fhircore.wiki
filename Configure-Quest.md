# How to Configure Quest

---
## Terminology
| **No** | **Terminology**          | **Description**                                                                                                                                                                                                                                                                      |
|:-------|:-------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | **Single APK Approach**  | This is a concept we are using to build the Quest Product. This concept states that all our applications (focusing on the different health verticals) can be curated by providing Quest with different configs to enable, disable & configure different features on the APK.         |
| 2      | **FHIRCore Engine**      | This is the technology that implements the concept. It Is the engine that powers Quest. This is the generic FHIR compatible code implementation. It interacts with the other libraries e.g Android FHIR SDK (By Google), FHIR P2P library that allows device to device sync of data. |
| 3      | **Quest**                | This is product built from the Single APK Approach powered  by FHIR Core engine.                                                                                                                                                                                                     |

## What is this documentation about?
- This document is about how to configure Quest to enable/disable features and configure them to meet your needs.
- To configure an app in Quest, you’ll need to make some changes to different configuration files. As a prerequisite you’ll need to do the following:
  1. Author the FHIR Content necessary for your Variant of Quest to work. Documentation on FHIR Resources can be found [here](https://www.hl7.org/fhir/resourcelist.html). Documentation on Quest specific Authoring can be found [here](https://github.com/opensrp/fhircore/wiki/Authoring-Questionnaires---Getting-Started).
     1. Authoring [Questionnaires](https://www.hl7.org/fhir/questionnaire.html).
     2. Authoring [PlanDefinitions](https://www.hl7.org/fhir/plandefinition.html) for any form of scheduling needed by you application. 
     3. Authoring [StructureMaps](https://www.hl7.org/fhir/structuremap.html) for [Extraction](https://hl7.org/fhir/uv/sdc/extraction.html).
     4. Authoring sample [CarePlans](https://www.hl7.org/fhir/careplan.html) & [Tasks](https://www.hl7.org/fhir/task.html) for your application.
  2. Update the Quest update the correct FHIR Server details & application branding. 
     - This is updating the following settings responsible for the servers the app users to authenticate, authorize and store data. 
       - **NB: -** This piece of configuration is bound to change once this [issue](https://github.com/opensrp/fhircore/issues/1332) is completed. This will move the configuration from the `~/local.properties` file to the `application_config.json` file.
     - This is the configuration of the Application Launcher Icon, Name and any other Assets that cannot but updated during runtime due to the Android Language security restrictions. 
  3. Author the Quest Configurations to enable/disable features and configure them to meet your needs.
     - This will be the main focus for this documentation. Here we get to configure different aspects of the application. The configurations divided in 3 sections
        1. [App Configurations](#1-app-configurations) -- These helps to configure the application as a whole. 
        2. [General Content Configurations](#2-general-content-configurations) -- These helps to configure the universally used content in the application.
        3. [UI/UX and Data Display Configurations](#3-uiux-and-data-display-configurations) -- These helps to configure the UI/UX and Data Display of the application.

### How to update the FHIR Server details and application branding
1. The FHIR Server details are used to instruct the application on where to authenticate, authorize and store data. These are stored in the `~/local.properties` file.
   - Follow the following instructions to update the FHIR Server details.
     - Clone the [FHIR Core repo](https://github.com/opensrp/fhircore). You can get to learn more on FHIR Core architecture [here](https://github.com/opensrp/fhircore/tree/main/android)
     - Create `~/local.properties` file and set the following properties. 
       - `OAUTH_BASE_URL` -- This is the URL to the Keycloak Realm used for Authentication and Authorization.
         - FHIRCore uses Keycloak for Authentication and Authorization. You can get to learn more about Keycloak [here](https://www.keycloak.org/).
         - Here is more documentation on [Keycloak Setup & Configuration](https://smartregister.atlassian.net/wiki/spaces/Documentation/pages/1628864513/Setting+up+Keycloak) and [Identity management on Keycloak](https://smartregister.atlassian.net/wiki/spaces/Documentation/pages/1903132677/Identity+Management+With+Keycloak) from our team. 
       - `OAUTH_CIENT_ID` -- This is OAUTH Client ID. Read more about the OAUTH Client ID [here](https://www.oauth.com/oauth2-servers/client-registration/client-id-secret/)
       - `OAUTH_CLIENT_SECRET` -- This is the OAUTH Client Secret. Read more about the OAUTH Client Secret [here](https://www.oauth.com/oauth2-servers/client-registration/client-id-secret/)
       - `OAUTH_SCOPE` -- This is the OpenID Connect protocol. Read more about OpenID Connect here: [here](https://openid.net/connect/)
       - `FHIR_BASE_URL` -- This is Base URL for the FHIR server used to store the data. FHIR Core is Developed and tested against the [HAPI FHIR Server](https://hapifhir.io/). 
     - Below is a sample of the configuration.
       ```properties
       OAUTH_BASE_URL=https://keycloak-stage.smartregister.org/auth/realms/FHIR_Android/
       OAUTH_CIENT_ID=fhir-core-client
       OAUTH_CLIENT_SECRET=xxxxxx
       OAUTH_SCOPE=openid
       FHIR_BASE_URL=https://fhir.labs.smartregister.org/fhir/
       ```
2. Quest uses the concept of [android flavours](https://developer.android.com/studio/build/build-variants#product-flavors) to enable multiple branding variations. Here we configure the following items.
   1. [Android Manifest](https://developer.android.com/guide/topics/manifest/manifest-intro) -- This helps us set the Application name and launcher icons.
   2. Add any new images used on the application e.g the logos. These are uploaded to the assets' folder.
      - The logos will show on the username/password and the pin login screen. 

### How to author the configurations for the different Quest features.
#### 1. App configurations

#### 2. General Content configurations

#### 3. UI/UX and Data Display configurations
