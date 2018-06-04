## /composition
### General

- [X] v0.1 -> all endpoints were tried to implemented in tests with at least one case. So there's test code or documentation of problem, if one occurred (see below)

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
  - [X] /composition/contribution ([ ] all status codes)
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
    - [X] tried but problem, see To Do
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
    - [X] tried but problem, see To Do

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
    - [X] see POST /soa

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
    - [X] see POST /soa

### To Do
- POST /composition/convert/json: wants templateId but API doesn't specify that
- raw test data for /generated
- understand and provide test calls (e.g. in Postman) for /soa