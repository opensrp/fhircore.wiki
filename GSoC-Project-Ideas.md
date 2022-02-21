# GSoC Project Ideas  
Last Updated Feb 21st 2022

## **Project 1**
### **Project Title :** FHIRPath & CQL Evaluation enhancements 

**Description**
FHIRPath is a path based navigation and extraction language, somewhat like XPath. Operations are expressed in terms of the logical content of hierarchical data models, and support traversal, selection and filtering of data. Its design was influenced by the need for path navigation, selection and formulation of invariants in both HL7 Fast Healthcare Interoperability Resources (FHIR) and HL7 Clinical Quality Language (CQL).

The Clinical Quality Language Specification [1] defines a representation for the expression of clinical knowledge that can be used within both the Clinical Decision Support (CDS) and Clinical Quality Measurement (CQM) domains. Although several standards exist for the expression of clinical quality logic, these standards are not widely adopted and present various barriers to point-to-point sharing of clinical knowledge artefacts such as lack of tooling, the complexity of implementation, or insufficient expressivity.[2]

**Expected outcomes**
1. Implement Java library for path selections, expressions and functions
1. Implement Java library for operations, aggregates and lexical elements, using Javascript library as an example
1. ll features of FHIRSpec requirements met. Note: As aggregates, types - reflection and functions - Math are only marked for standard trial use there may be some problems with implementing them
    

**Skills required / preferred**
**Required**:
1. Android programming
    
**Preferred**:
1. Kotlin
2. Knowledge of CQL and FHIR
3. Interest in Healthcare interoperability

**Grading** : Medium



## **Project 2**
### **Project Title :** Expression-based population 

**Description**
Proposing to work on an Expression-based population. The data capture library is a partial implementation of the FHIR SDC specification. This project will add the ability to populate an FHIR Questionnaire for viewing or editing following the SDC specification (Expression-based population). This approach to the population is more generic. It supports retrieving data from any queryable FHIR resources available on the source system. Those queries can be based on the context in which the QuestionnaireResponse is being generated and/or on the results of other queries. Furthermore, it permits FHIRPath and CQL operations to be done on the resulting data such as calculations, conditional determinations, etc.


**Expected outcomes**
1. Create a sample questionnaire 
2. Add Expression based extraction 
3. Extract & Store extracted resources 
4. Load save resources 
    

**Skills required / preferred**
**Required**:
1. Android programming
    
**Preferred**:
1. Kotlin
2. Knowledge of Structured Data Capture Library,  Extraction methods & Population methods 
3. Interest in Healthcare interoperability

**Grading** : Medium



## **Project 3**
### **Project Title :** Location Mapping Widget Support in SDC 

**Description**
Add a location widget that allows you to submit the location with GPS coordinates and location details as FHIR Location resources
Describe the solution you'd like

**ANC Usecase**
In the ANC use case, add a location of a facility or a family residence or village during a family registration/enrollment Encounter that will in turn reference a Patient plus a Practitioner. Tagged via Encounter. location This should submit a location payload tagged to a patient while enrolling ANC Clients or registering a family and its householder members
    

**Expected outcomes**
1. Add location mapping widget to a questionnaire  
2. Get the GPS Coordinates of a given point/location 
3. Save the GPS coordinates 
4. Add the Coordinates to a Questionnaire response 
5. Extract the location details and link them to a structure (Building where a household resides)
    

**Skills required / preferred**
**Required**:
1. Android programming
    
**Preferred**:
1. Kotlin
2. Usage of GeoJson
3. Interest in Healthcare interoperability

**Grading** : Medium





## **Project 4**
### **Project Title :** Implementation and UI Development of Android FHIR (FHIR Profile  - IPS)

**Description**
An International Patient Summary (IPS) document is an electronic health record extract containing essential healthcare information about a subject of care. As specified in EN 17269 and ISO/DIS 27269, it is designed for supporting the use case scenario for ‘unplanned, cross border care’, but it is not limited to it. It is intended to be international, i.e., to provide generic solutions for global application beyond a particular region or country.
    

**Expected outcomes**
1. Implement synchronization in a separate module. Sync will take place periodically.
1. Research on Full text search and implement it.
1. Research on switching from Retrofit to Hapi Android Client, and implement it if it's possible to do so.
1. Implementation of composite search.
1. Implementation of FHIR Profiles
1. Splitting of the long questionnaires forms into segments so that it becomes easy for the users to fill them.
1. Storing information on incomplete questionnaires.
1. Enhancement of the UI of all the three Apps and make them as user friendly as possible.
1. Implement user-friendly special features like:
1. Gestures control for movement between pages
1. Implement Voice mode interaction with the app, in local languages, in areas like search, form filling etc.
1. Add Tutorial Pages during the start of the apps (to be shown, when users open the app for the first time), to inform the user how to use the app.
1. Write scripts to auto-generate APKIn-app files, when some PR’s get merged and store them in a different branch, for an easy check.
1. Fix existing bugs, and solve existing issues.
1. Cover the entire codebase with Unit Tests/Instrumentation Test/ Integration Test.

    

**Skills required / preferred**
**Required**:
1. Android programming
    
**Preferred**:
1. Kotlin
2. Material Design
3. Jetpack Compose
3. Interest in Healthcare interoperability

**Grading** : Medium

