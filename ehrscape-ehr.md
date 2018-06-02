## /ehr
### General

- [X] v0.1 -> all endpoints were tried to implemented in tests with at least one case. So there's test code or documentation of problem, if one occurred (see below)

### POST

- [ ] POST ([ ] all status codes)
  - [X] /ehr ([ ] all status codes)

### GET

- [ ] GET ([ ] all status codes)
  - [X] /ehr ([ ] all status codes)
  - [X] /ehr/{ehrId} ([ ] all status codes)
  - [ ] /ehr/{ehrId}/folder ([ ] all status codes)
    - [X] tried but problem, see To Do

### PUT

- [ ] PUT ([ ] all status codes)
  - [ ] /ehr/{ehrId}/folder ([ ] all status codes)
    - [X] tried but problem, see To Do
  - [ ] /ehr/{ehrId}/status ([ ] all status codes)
    - [X] body: application/json
    - [ ] body: application/xml
  - [ ] /ehr/{ehrId}/status/other_details
    - [ ] body: application/json
      - [X] tried but problem, see To Do
    - [ ] body: application/xml

### To Do
- Status: PUT seems to have different paths then API spec; Tests are missing validation and test data
    - Detail: .../{ehrId}/{func} is here .../{func}/{ehrId}
- GET folder needs to PUT folder first