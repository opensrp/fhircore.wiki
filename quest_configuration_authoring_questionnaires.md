# **Authoring Questionnaires - Getting Started**

For team members, not comfortable authoring JSON forms, online tools allow the user to build questionnaires via a more accessible web UI. These questionnaires can then be exported as JSON files. [Skjemabygger](https://formdesigner.helsenorgelab.no/) is an open-source tool that we are currently building on top of, so we’ll use it as a key reference.

### To start building a questionnaire with the form builder

Either import an existing file to edit or start from scratch

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9c4a4cf5-012b-4aa6-8a43-5ae3499dfa5e/Untitled.png)

After, you’ll get a layout as shown below. On the left, we have a list of items/elements. The first decision you must make is what kind of item are you adding to your form. Do you want to add a question? If so, what type? Do you want to record a date? A number? Once you’ve selected the type of item you want to add to the questionnaire (in the case of this form builder, by dragging the item over), you then need to add some attributes to it

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/58bdd283-17fe-4690-bee0-b65fe87c5874/Untitled.png)

To add attributes, such as whether the choice is mandatory, system to be used etc., to your elements you’ll need to click on the element you want to edit and a menu will pop on your right-hand side as shown below.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/073e30a3-eb36-4dd1-88b2-ac2587efb951/Untitled.png)

Now, let’s say you want to add a second question about the Birth certificate issuance date. And we want to make sure that there is conditional logic in place so that that question is only shown if the user has a valid birth certificate. To do this, you need to add conditions. As you can see in the image below, we want the answer to the first question to have a specific value (Does the child have a birth certificate?), so you select “is equal to.”

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c8e5fa1f-e763-41d4-a309-7d36f9859756/Untitled.png)

Once you are done authoring the questions you can preview the question using the preview button. After that, you can click on save and a JSON file will be downloaded ready to be posted to the server.

### **More on Questionnaire Item Attributes**

There are a good number of attributes that you can configure for each item in a questionnaire, but for our purposes, we will focus on a few key attributes.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bfaec6a8-49e2-43a4-a6ca-eefea5bcb3cc/Untitled.png)

- **Link Id** - The linkId element on questions and groups establishes a link between elements in a QuestionnaireResponse and their definition inside a Questionnaire. This is the only way to link between the groups and questions in a Questionnaire and QuestionnaireResponse. These are not displayed to end-users.
    - The link IDs for groups and questions must be unique within the questionnaire
    - This ''can'' be a meaningful identifier (e.g. a LOINC code) but is not intended to have any meaning. GUIDs or sequential numbers are appropriate here.
    - When using the builder, these are automatically generated
- **Item type** [[Questionnaire.item.type](https://www.hl7.org/fhir/questionnaire-definitions.html#Questionnaire.item.type)] - whether text for display, a grouping of other items or a particular type of data to be captured (string, integer, coded choice, etc.)
    - **Question** items ask a specific question to which an answer may be given. There isn't a single type for question items. Instead, the type conveys the data type of the answer for the question (date, choice, text, etc). If an item isn't a 'display' or a 'group', then it's a question that allows a particular type of answer to be gathered.
    - **Group** items organize the content of the questionnaire into sections, sub-sections, etc. Groups don't have answers associated with them directly, but generally contain child 'question' items that do.
    - **Display** items convey text to be rendered on the form that won't capture data. This might include copyright or authorship information, instructions or other background information.

  **Item name/text** - this is the text that will show to the end-user

  **[Item coding system](https://www.hl7.org/fhir/codesystem.html#hierarchy)** - declares the existence of and describes a code system or code system supplement and its key properties, and optionally defines a part or all of its content. It is unclear at this point whether we will use this attribute, but you could imagine deploying it to map to ICD-11.

    - Expected input: a URL
    - The **CodeSystem resource** is used to declare the existence of a code system, and its key properties
    - To help understand how item LinkIDs and coding work, it was helpful to look at an example of how these prepopulate if you pull in a condition from LOINC: *Example of “Respiratory Failure”*
        - Item Name: Respiratory Failure
        - LinkID: /58116-5
        - Item coding system: [http://loinc.org](http://loinc.org/)
        - Item code: 58116-5
- Other basic attributes allow you to set rules such as making an answer required or whether or not a question can have multiple answers or just one
- Other advanced attributes allow you to:
    - Add a help button with custom text
    - Add validations to the possible answers
    - Customize the display
    - Add a link to FHIR observations
    - Create a FHIR variable
    - Hide fields
