# Overview

The goal of this document is to provide a high-level orientation on how to configure an app in Quest Below topics will be covered

- FHIR questionnaires and guidance on how to write one using an online form builder such as [Skjemabygger](https://formdesigner.helsenorgelab.no/) or [NLM Form Builder](https://lhcformbuilder.nlm.nih.gov/) (as opposed to drafting them as JSONs)
- Guidance on how to update/post questionnaires to the server
- Configure Quest to use specific questionnaires for a basic data collection workflow

---

## **A Brief Intro to FHIR Resources**

At the highest level, FHIR is a standard that was built to facilitate the exchange of health care data. In what has been a previously incredibly siloed and duplicative space, this would allow for tools or systems built on or interoperable with FHIR to all speak to one another. You can imagine an instance where a private program’s data feeds seamlessly into a national reporting tool or a patient’s mobile health record could be read across health care providers.

In order to do this, the creators needed to build standard ways of representing the core components of health systems across contexts. These key components in FHIR are building blocks called [“resources.”](https://www.hl7.org/fhir/resourcelist.html) Resources define the component data elements, constraints on data, and data relationships that together make up an exchangeable patient record. More technically, resources are the data packages used to send or receive data from a FHIR repository. Familiar examples of resources include patients, practitioners, conditions, observations, appointments, etc. Patients are a great resource to start with. For example, the Patient Resource packages basic patient demographics (name, age, sex), contact information, and links to a clinician or organization stored in a different Resource.

## What Are Questionnaires?

[Questionnaires](https://www.hl7.org/fhir/questionnaire.html) are one of these resources. A questionnaire resource is an organized collection of questions for the purpose of collecting information from patients or other stakeholders in the healthcare domain. In essence, they are the FHIR equivalent to “forms” in OpenSRP. And much like forms, a questionnaire defines the questions to be asked, how they are ordered and grouped, and what the constraints are on the allowed answers. Questionnaires may also feature items beyond questions, such as instructional text or images. Some common examples of how questionnaires are utilized in the health system include patient registration or intake, medical history, and clinical evaluation forms. Taking the example of OpenSRP, a registration questionnaire is what will open when you hit the “Add Family” button in a CHW app.

Much like before with forms, questionnaires represent the key data collection interactions in our apps, and PMs will likely continue to spend a good amount of time with clients helping define the items in the questionnaires. But, with the tools discussed below, PMs will now also be able to author the questionnaires themselves - allowing for faster feedback loops and better product ownership. Eventually, this will be something we can offer our partners as well, providing both more ownership in the content definition process and the ability to make edits on their own down the line.

## **I Submitted a Questionnaire - What’s Next?**

Once a questionnaire is completed and submitted, another resource called a [QuestionnaireResponse](https://www.hl7.org/fhir/questionnaireresponse.html) is generated. This resource holds all the data inputted by the end-user. A QuestionnaireResponse is not the same thing as an encounter, which are what is generated at form submission in OpenSRP. A QuestionnaireResponse does, however, have encounter elements that can be used to link them to the overall encounter within which the questionnaire was filled out. There is more on this distinction in the QuestionnaireResponse page linked above.

The last item to touch on here before diving into authoring questionnaires and their individual items and attributes is the concept of [resource extraction](http://hl7.org/fhir/uv/sdc/2019May/extraction.html). The general recommendation in FHIR is to use questionnaires for raw data capture but then to convert the resulting QuestionnaireResponse instances into other FHIR resources. This is because data gathered using different questionnaires - or even different versions of the same questionnaire - is often not comparable. It is also not very searchable or easily integrated with discrete data sources. This allows us to compare the same component of a patient resource across patients, instead of trying to reconcile two pieces of raw demographic data that may have been collected in a slightly different manner.

Extracting data from a QuestionnaireResponse is a complex process, which involves various extraction methods such as StructureMap based, Definition based and Observation-based extraction. QuestionnaireResponse extract takes in a completed QuestionnaireResponse and returns either an individual FHIR resource or a Bundle of resources, depending on the type of Questionnaire. The extracted resources might include Observations, MedicationStatements and other standard FHIR resources which can then be shared and manipulated. This process can be used to update existing resources. The linked page above provides more information on the different extraction methods, but how we decide to utilize these gets into engineering implementation territory, so we’ll leave this conversation off here.
