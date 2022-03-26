# Authoring Questionnaires - Registration Questionnaires with StructureMaps for extraction

## Authoring Questionnaires
* Using the documentation https://github.com/opensrp/fhircore/wiki/Authoring-Questionnaires---Getting-Started author the desired questionnaire. A sample family registration questionnaire can be found [here](https://github.com/opensrp/fhircore/wiki/Sample-Family-registration-questionnaire)
- The following items have to be added after the questionnaire authoring using the https://formdesigner.helsenorgelab.no/ tool mentioned in the documentation found [here](https://github.com/opensrp/fhircore/wiki/Authoring-Questionnaires---Getting-Started). 

```json
"extension": [
    {
      "url": "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-targetStructureMap",
      "valueCanonical": "https://fhir.labs.smartregister.org/StructureMap/103346"
    }
  ]
```
- This defines the StructureMap to be used to extract the Questionnaire Response to FHIR resources. Remember to replace the https://fhir.labs.smartregister.org with your own server URL. `103346` should also be replaced with the actual StructureMap Id from your server. 

```json
"definition": "http://hl7.org/fhir/StructureDefinition/Patient#Patient.address.district",
```
- Gives the definition of what the field in the questionnaire should be extracted to. 

```json
 "extension": [
        {
          "url": "http://hl7.org/fhir/uv/sdc/StructureDefinition/sdc-questionnaire-initialExpression",
          "valueExpression": {
            "language": "text/fhirpath",
            "expression": "Patient.address.district"
          }
        }
      ]
```
- Defines the initial expression to be used to fetch the data from a resource. In this case, we are using the Patient Resource. 

## StructureMap sample and StructureMap JSON generation. 
- StructureMaps are used for questionnaire response extraction. This is written using the [FHIR Mapping Language](https://www.hl7.org/fhir/mapping-language.html). The following [tutorial](https://www.hl7.org/fhir/mapping-tutorial.html) will helps understanding how to author the StrucutreMaps.
- A sample StructureMap for the above-linked Questionnaire can be found [here](https://github.com/opensrp/fhircore/wiki/Sample-Family-registration-questionnaire-StructureMap).

```
map "https://fhir.labs.smartregister.org/fhir/StructureMap/103346" = 'eCBIS Add Family Member Registration'
``` 
- This line describes the server URL & name for the StructureMap 

```
uses "http://hl7.org/fhir/StructureDefinition/QuestionnaireReponse" as source
uses "http://hl7.org/fhir/StructureDefinition/Bundle" as target
uses "http://hl7.org/fhir/StructureDefinition/Patient" as target
```
- This defines the `source` & `target` of the StructureMap extraction

- The rest of the pieces with the `group` prefix are the methods to extract the different QuestionnaireResponse items into the Patient Resource. 

### How to generate the StructureMap JSON (workaround)
- Right now we are using a test on the StructureMap Utill class to generate the StructureMap JSON. Replace the created StructureMap `.txt` file with the one [here](https://github.com/opensrp/fhircore/blob/23f8e662c7cf80d67f77c3bbd255624b98cf76a7/android/eir/src/test/java/org/smartregister/fhircore/eir/StructureMapTestUtilities.kt#L51)
- Set a breakpoint on this [line](https://github.com/opensrp/fhircore/blob/23f8e662c7cf80d67f77c3bbd255624b98cf76a7/android/eir/src/test/java/org/smartregister/fhircore/eir/StructureMapTestUtilities.kt#L70) and copy the JSON generated and post it to the URL FHIR server. 