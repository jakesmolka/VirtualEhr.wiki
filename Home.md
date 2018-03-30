# Test Coverage
## /composition
### POST

- [ ] POST (8 times) ([ ] all status codes)
  - [ ] /compositon ([ ] all status codes)
    - [X] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
    - In all combinations with:
    - [ ] body: application/json
    - [ ] body: application/xml
  - [ ] /compositon/contribution ([ ] all status codes)
  - [ ] /compositon/convert/json ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [ ] format: raw
  - [ ] /compositon/convert/tdd ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [ ] format: raw
  - [ ] /compositon/generated ([ ] all status codes)
    - [ ] body: application/json
    - [ ] body: application/xml
  - [ ] /compositon/getByAql ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
    - In all combinations with:
    - [ ] body: application/json
    - [ ] body: application/xml
  - [ ] /compositon/getByUids ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
  -   [ ] /compositon/soa ([ ] all status codes)

### GET

- [ ] GET (3 times) ([ ] all status codes)
  - [ ] /compositon/{uid} ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [X] format: raw
    - [X] format: tdd
  - [ ] /compositon/{uid}/signature ([ ] all status codes)
  - [ ] /compositon/soa/{uid} ([ ] all status codes)

### DELETE

- [ ] DELETE (2 times) ([ ] all status codes)
  - [ ] /compositon/{uid} ([ ] all status codes)
  - [ ] /compositon/{uid}/signature ([ ] all status codes)

### PUT 

- [ ] PUT (3 times) ([ ] all status codes)
  - [ ] /compositon/{uid} ([ ] all status codes)
    - [ ] format: flat
    - [ ] format: structured
    - [ ] format: raw
    - [ ] format: tdd
    - In all combinations with:
    - [ ] body: application/json
    - [ ] body: application/xml
  - [ ] /compositon/{uid}/signature ([ ] all status codes)
    - [ ] body: application/json
    - [ ] body: application/xml
    - [ ] body: text/plain
    - [ ] body: text/xml
  - [ ] /compositon/soa/{uid} ([ ] all status codes)

## /query
TODO

## /ehr
TODO