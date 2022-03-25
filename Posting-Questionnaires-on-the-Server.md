# Posting Questionnaires on the Server

To successfully post the questionnaire to the server, the following pre-requisite have to be fulfilled.

1. A questionnaire to be posted
2. A server URL for where to post the questionnaire. 

## Questionnaire to be posted

Open the JSON file and validate that the following attributes exist on your questionnaire (as shown below)

- **ResourceType** - The type of resource
- **ID** - ID for the resource
- **Name** - Name of the resource. Used to determine what questionnaire is served to the user eg. birth registration
- **Title** - Title of the resource eg birth registration
- **Publisher** - Determine if the resource will be fetched during configuration setup
- **UseContext**
    - System
    - Code

```json
{
  "resourceType": "Questionnaire",
  "id": "***",
  "language": "nb-NO",
  "name": "***",
  "title": "***",
  "subjectType": [
    "Patient"
  ],
  "publisher": "***",
  "useContext": [
    {
      "code": {
        "system": "http://hl7.org/fhir/codesystem-usage-context-type.html",
        "code": "focus"
      },
      "valueCodeableConcept": {
        "coding": [
          {
            "system": "***",
            "code": "***",
            "display": "***"
          }
        ]
      }
    }
  ]
}
```