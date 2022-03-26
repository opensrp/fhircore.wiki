```
map "https://fhir.labs.smartregister.org/fhir/StructureMap/103346" = 'eCBIS Add Family Member Registration'

uses "http://hl7.org/fhir/StructureDefinition/QuestionnaireReponse" as source
uses "http://hl7.org/fhir/StructureDefinition/Bundle" as target
uses "http://hl7.org/fhir/StructureDefinition/Patient" as target

group eCBISAddFamilyMemberRegistration(source src : QuestionnaireResponse, target bundle: Bundle) {
    src -> bundle.type = 'collection' "rule_bundle_type";
    src -> bundle.entry as entry, entry.resource = create('Patient') as patient then
        ExtractPatient(src, patient), ExtractFamilyFlag(src, bundle, patient) "rule_bundle_entries";
}

group ExtractPatient(source src : QuestionnaireResponse, target patient : Patient) {
       src -> patient.id = uuid() "rule_patient_id_generation";

       src -> patient.name = create('HumanName') as patientName then {
           src -> patientName.family = evaluate(src, $this.item.where(linkId = '8fb87910-d900-4eea-dbba-dcf76ee6806d')
           .answer.value) "rule_patient_family_name";
           src -> patientName.given = evaluate(src, $this.item.where(linkId = 'e6306275-b989-4375-8527-3a56092081b8').answer.value
           "rule_patient_given_name";
       } "rule_patient_name";

       src -> patient.identifier = create('Identifier') as patientIdentifierNationalId then {
         src -> patientIdentifierNationalId.value = evaluate(src, $this.item.where(linkId = 'ed77104e-c279-4030-ab20-8cd99ca99ca9').answer.value)
         "rule_patient_identifier_national_id_value";
         src -> patientIdentifierNationalId.use = "official" "rule_patient_identifier_national_id_use";
       } "rule_patient_identifier_national_id";

       src -> patient.identifier = create('Identifier') as patientIdentifierOpenSRPId then {
          src -> patientIdentifierOpenSRPId.value = evaluate(src, $this.item.where(linkId = '06cbc503-3fa3-49f4-d0d7-9f427c0c6dd9').answer.value)
          "rule_patient_identifier_opensrp_id_value";
          src -> patientIdentifierOpenSRPId.use = "usual" "rule_patient_identifier_opensrp_id_use";
       } "rule_patient_identifier_opensrp";

       src -> patient.identifier = create('Identifier') as patientIdentifier then {
          src -> patientIdentifier.value = uuid() "rule_patient_identifier_value";
          src -> patientIdentifier.use = "secondary" "rule_patient_identifier_use";
       } "rule_patient_identifier";

       src -> patient.gender = evaluate(src, $this.item.where(linkId = '77e32953-0679-48b5-f004-1ab4a4ac0271').answer.value.code) "rule_patient_gender";

        src.item as patient_dob where(linkId = 'cd8e3d6d-e9ff-458d-d122-57070bebffaf') then {
                 patient_dob.answer first as patientBirthDateAnswer then {
                         patientBirthDateAnswer.value as val -> patient.birthDate = val "rule_patient_dob_answer";
                 } "rule__first_patient_dob";
             } "rule_patient_dob";

        src.item as patient_age where(linkId = '8460d986-ef71-4997-80ee-7887d8c345e7' and answer.count() > 0) -> patient
               .birthDate = evaluate(patient_age, today() - ($this.answer.value.toString() + ' year').toQuantity())
               "rule_patient_age";

       src -> patient.active = evaluate(src, $this.item.where(linkId = '66e8c2d2-b7df-4c03-bc85-383659b4bed8').answer.value)
       "rule_patient_active";

       src -> patient.address = create('Address') as patientAddress then {
          src -> patientAddress.district = evaluate(src, $this.item.where(linkId ='7d9dba4c-7407-4eb2-d791-2d1834b6afcc').answer.value) "rule_patient_address_district";
          src -> patientAddress.use = "home" "rule_patient_address_use";
          src -> patientAddress.type = "physical" "rule_patient_address_type";
       } "rule_patient_address";

       src.item as item_head where (linkId = 'head_record_id') -> patient.link = create('Patient_Link') as link then {
           src -> link.type = 'refer' "rule_patient_link_type";
           src -> link.other = create('Reference') as other then {
               src -> other.reference = evaluate(item_head, 'Patient/' + answer.value) "rule_patient_link_reference";
           } "rule_patient_link_other";
       } "rule_patient_link";
}

group ExtractFamilyFlag(source src : QuestionnaireResponse, target bundle : Bundle, target patient : Patient) {
   // add family tag and flag if response has family item
   src.item as item_family where (linkId = 'family') -> c("https://www.snomed.org", "35359004", "Family") as familyCode then {
      // bug in fhir sdk which does not set display value of coding
      src -> familyCode.display = 'Family' "r_fm_code_disp";

      src -> patient.meta = create("Meta") as meta then {
          src -> meta.tag = familyCode "r_p_tag_fmly";
      } "r_p_tag";

      src -> patient.extension = create("Extension") as ext then {
          src -> ext.url = 'http://hl7.org/fhir/StructureDefinition/flag-detail' "r_p_ext_fmly_url";
          src -> ext.value = 'Family' "r_p_ext_fmly_val";
      } "r_p_ext";

      src -> bundle.entry as entry, entry.resource = create('Flag') as flg then {
        src -> flg.id = uuid() "r_f_id";
        src -> flg.period = create('Period') as fPer then {
            src -> fPer.start = evaluate(src, now()) "r_f_start_date";
        } "r_f_per";
        src -> flg.status = 'active' "r_f_status";
        src -> flg.subject = reference(patient) "r_c_sub";
        src -> flg.code = create('CodeableConcept') as ccFamily then {
          src -> ccFamily.coding = familyCode "r_f_code_fmly";
          src -> ccFamily.text = "Family" "r_f_cod_text";
       } "r_f_code";
      } "r_flag";
   } "r_family";
}
```