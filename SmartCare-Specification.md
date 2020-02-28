FHIR Adapter is used to expose SmartCare data, i.e. Condition FHIR resource.
== Condition Resource ==
<code>
{
  "resourceType": "Condition",
  "id": "1",
  "identifier": [
    {
      "system": "http://mu.edu.et/SmartCare",
      "value": "1"
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://fhir.de/CodeSystem/dimdi/icd-10-gm",
        "version": "2017",
        "code": "TEST1234"
      }
    ]
  },
  "subject": {
    "reference": "Patient/1"
  },
  "onsetDateTime": "2020-02-27T11:56:28+03:00"
}
</code>

== Patient Record ==
{
  "resourceType": "Patient",
  "identifier": [
    {
      "system": "http://mu.edu.et/SmartCare",
      "value": "1"
    }
  ],
  "gender": "male",
  "birthDate": "2010-02-28"
}