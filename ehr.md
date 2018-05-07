## /ehr
### POST

- [ ] POST ([ ] all status codes)
  - [X] /ehr ([ ] all status codes)

### GET

- [ ] GET ([ ] all status codes)
  - [X] /ehr ([ ] all status codes)
  - [X] /ehr/{ehrId} ([ ] all status codes)
  - [X] /ehr/{ehrId}/folder ([ ] all status codes)

### PUT

- [ ] PUT ([ ] all status codes)
  - [X] /ehr/{ehrId}/folder ([ ] all status codes)
  - [ ] /ehr/{ehrId}/status ([ ] all status codes)
    - [X] body: application/json
    - [ ] body: application/xml
  - [ ] /ehr/{ehrId}/status/other_details
    - [X] body: application/json
    - [ ] body: application/xml

### To Do
- Status: PUT seems to have different paths then API spec; Tests are missing validation and test data
    - Detail: .../{ehrId}/{func} is here .../{func}/{ehrId}