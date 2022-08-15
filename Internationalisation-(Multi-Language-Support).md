## FHIR Resources MLS
This is supported natively as documented in the HL7 FHIR Spec using language extension. See [HL7 FHIR Language Extension](http://www.hl7.org/fhir/languages.html##ext)

**Sample usage:**

```json
...

      "linkId": "PR-gender",
      "definition": "http://hl7.org/fhir/StructureDefinition/Patient#Patient.gender",
      "text": "Sex *",
      "_text": {
        "extension": [ {
          "url": "http://hl7.org/fhir/StructureDefinition/translation",
          "extension": [ {
            "url": "lang",
            "valueCode": "sw"
          }, {
            "url": "content",
            "valueString": "Jinsia *"
          } ]
        } ]
      },
      "type": "choice",
      "required": true,
      "answerOption": [ {
        "valueCoding": {
          "system": "http://hl7.org/fhir/administrative-gender",
          "code": "female",
          "display": "Female",
          "_display": {
            "extension": [ {
              "url": "http://hl7.org/fhir/StructureDefinition/translation",
              "extension": [ {
                "url": "lang",
                "valueCode": "sw"
              }, {
                "url": "content",
                "valueString": "Mwanamke"
              } ]
            } ]
          }
        }
      }, {
        "valueCoding": {
          "system": "http://hl7.org/fhir/administrative-gender",
          "code": "male",
          "display": "Male",
          "_display": {
            "extension": [ {
              "url": "http://hl7.org/fhir/StructureDefinition/translation",
              "extension": [ {
                "url": "lang",
                "valueCode": "sw"
              }, {
                "url": "content",
                "valueString": "Mwanaume"
              } ]
            } ]
          }
        }
      } ]

```

## Single APK Configs MLS

Translation files are key value `.properties` files that are added to the server as Binary resources. These are then referenced in the `composition_config.json` file for downloading during sync for unmarshalling.

Conventionally, the `.properties` files (mainly used in Java related technologies) use the dot notation for the keys. This also helps when decoupling localisation for tools like Transifex that accept this format. On FHIR Core we recommend the format with equals sign as separator.

For more on the .properties file notation, see documentation here

```json
    {
      "title": "Translation configurations",
      "mode": "working",
      "section": [
        {
          "title": "Translation English",
          "focus": {
            "reference": "Binary/21111111",
            "identifier": {
              "value": "strings"
            }
          }
        },
        {
          "title": "Translation Swahili",
          "focus": {
            "reference": "Binary/21111112",
            "identifier": {
              "value": "strings_sw"
            }
          }
        }
```
Please note, the file identifiers above follow the Android format and can include country and variants as well as part of the qualifier e.g. for a translations specifically for _Kenyan Swahili_ the identifier would read `strings_sw_KE`. For more see documentation on [Android Locales](https://developer.android.com/reference/java/util/Locale). 

Also note, we use the base identifier/prefix `strings` which follows the Android `strings.xml` convention

Content of `strings` file
```properties
   search.by.name=Search by name
```

Content of `strings_sw` file (Swahili translations)
```properties
   search.by.name=Tafuta kwa jina
```
Sample register configuration file with a usage entry

```json
...
,
  "searchBar": {
    "visible": true,
    "display": "{{ search.by.name }}",
    "computedRules": [
      "familyName","familyId"
    ]
  }

```

### Rules engine support

Content of `strings` file with rules engine placeholders. These placeholders will then get evaluated and replaced with actual values
```properties 
 family.name.family=@{familyName} Family
 id.family.id=ID: @{familyId}
```