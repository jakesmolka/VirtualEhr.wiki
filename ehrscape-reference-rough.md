# Status of first tests for EhrScape API

## Intro

Double-checklist for test implementation (first box) and Postman collection implementation to try test cases with existing EhrScape instance (second box).

## /session

- [ ] [X] POST /session
- [ ] [X] DELETE /session
- [ ] [X] PUT /session
- [ ] [X] PUT /session/ehr/{ehrId}
- [ ] [X] PUT /session/ehr/{subjectNamespace}/{subjectId}

## /demographics

- [ ] [X] POST /demographics/party
- [ ] [X] GET /demographics/party/{partyId}
- [ ] [ ] PUT /demographics/party
    - `405 RESTEASY013042: Not allowed` ?
- [ ] [X] GET /demographics/party/query
- [ ] [X] POST /demographics/party/query
- [ ] [X] GET /demographics/ehr/{ehrId}/party
- [ ] [X] DELETE /demographics/party/{partyId}

## /ehr

- [ ] [X] POST /ehr
- [ ] [X] GET /ehr
- [ ] [X] GET /ehr/{ehrId}
- [ ] [ ] PUT /ehr/status/{ehrId}
    - `405 RESTEASY013042: Not allowed` ?

## /template

- [ ] [X] POST /template
- [ ] [X] GET /template
- [ ] [X] GET /template/{templateId}
- [ ] [X] GET /template/{templateId}/example

## /query

- [ ] [X] GET /query
- [ ] [X] POST /query

## /composition

- [ ] [X] POST /composition
- [ ] [X] GET /composition/{uid}
- [ ] [X] DELETE /composition/{uid}

## /form

- [ ] [X] GET /form
- [ ] [X] GET /form/{name}/{version}
- [ ] [X] GET /form/{name}/{version}/resource/{resource}

## /presentation

- [ ] [X] POST /presentation

## /view

- [ ] [X] GET /view/{ehrId}/allergy
- [ ] [X] GET /view/{ehrId}/blood_pressure
- [ ] [X] GET /view/{ehrId}/body_temperature
- [ ] [X] GET /view/{ehrId}/height
- [ ] [X] GET /view/{ehrId}/labs
- [ ] [X] GET /view/{ehrId}/medication
- [ ] [X] GET /view/{ehrId}/problem
- [ ] [X] GET /view/{ehrId}/pulse
- [ ] [X] GET /view/{ehrId}/spO2
- [ ] [X] GET /view/{ehrId}/weight

## /smart/recors
To do

## /tagging
To do

## /import
To do