# Models Wiki

This page is for sharing our ideas about the models we want in our app.

## User/Account Model
```
firstname: String
lastname: String
birthdate: date
email: string
profileUrl: String
password
[associate with patient model], one to many
```

## Patient Model
```
firstname: String
lastname: String
birthdate: date
email: string
phone_number: string
profileUrl: String
[associate with medication model]
[maybe add ability to pre-fill with account/user info by checkbox]
```

## Medication Model
```
genericname: String
brandname: String
currentquantity: Number
dosagedays: array of weekdays [every day, sun, mon, tues, etc.]
dosagetimes: [breakfast, lunch, dinner]
dosageamount: []
notes: []
prescriber: [do we want to have a doctor model]
```

possible questions: 
- are dosage times the same every dosage day?
- are dosage amounts the same each time, if not how do we account for that?

## Pharmacy Model
```
pharmacy name:
pharmacy phone number:
pharmacy hours:
pharmacy fax #:
```

## Event Model (optional?)
- for entering doctor appointments and other medical-related items

__IDEA__: maybe we should have the display look like one of those weekly pill boxes

__IDEA__: give option to upload photo of pill or pill bottle and display with medicine




