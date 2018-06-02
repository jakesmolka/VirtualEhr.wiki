## /composition
### POST

- [ ] POST ([ ] all status codes)
  - [ ] /composition ([ ] all status codes)
    - [X] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
    - In all combinations with:
    - [ ] body: application/json ([X] flat, [ ] structured, [ ] raw, [ ] tdd)
    - [ ] body: application/xml ([ ] flat, [ ] structured, [ ] raw, [ ] tdd)
  - [ ] /composition/contribution ([ ] all status codes)
  - [ ] /composition/convert/json ([ ] all status codes)
    - [ ] format: flat
      - [X] tried but problem, see To Do
    - [ ] format: structured
    - [ ] format: raw
  - [ ] /composition/convert/tdd ([ ] all status codes)
    - [X] format: flat
    - [ ] format: structured
    - [ ] format: raw
  - [ ] /composition/generated ([ ] all status codes)
    - [ ] body: application/json
    - [ ] body: application/xml
  - [ ] /composition/getByAql ([ ] all status codes)
    - [X] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
    - In all combinations with:
    - [ ] body: application/json ([X] flat, [ ] structured, [ ] raw, [ ] tdd)
    - [ ] body: application/xml ([ ] flat, [ ] structured, [ ] raw, [ ] tdd)
  - [ ] /composition/getByUids ([ ] all status codes)
    - [X] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
  - [ ] /composition/soa ([ ] all status codes)

### GET

- [ ] GET ([ ] all status codes)
  - [ ] /composition/{uid} ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [X] format: raw
    - [X] format: tdd
    - In all combinations with:
    - [ ] body: application/json ([ ] flat, [ ] structured, [X] raw, [ ] tdd)
    - [ ] body: application/xml ([ ] flat, [ ] structured, [ ] raw, [X] tdd)
  - [X] /composition/{uid}/signature ([ ] all status codes)
  - [ ] /composition/soa/{uid} ([ ] all status codes)

### DELETE

- [ ] DELETE ([ ] all status codes)
  - [X] /composition/{uid} ([ ] all status codes)
  - [X] /composition/{uid}/signature ([ ] all status codes)

### PUT 

- [ ] PUT ([ ] all status codes)
  - [ ] /composition/{uid} ([ ] all status codes)
    - [X] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
    - In all combinations with:
    - [ ] body: application/json ([X] flat, [ ] structured, [ ] raw, [ ] tdd)
    - [ ] body: application/xml ([ ] flat, [ ] structured, [ ] raw, [ ] tdd)
  - [ ] /composition/{uid}/signature ([ ] all status codes)
    - [ ] body: application/json
    - [ ] body: application/xml
    - [X] body: text/plain
    - [ ] body: text/xml
  - [ ] /composition/soa/{uid} ([ ] all status codes)

### To Do
- POST /composition/convert/json: wants templateId but API doesn't specify that
- raw test data for /generated
- understand and provide test calls (e.g. in Postman) for /soa