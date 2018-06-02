## /query

### General
- [X] v0.1 -> all endpoints were tried to implemented in tests with at least one case. So there's test code or documentation of problem, if one occurred (see below) 

### POST

- [ ] POST ([ ] all status codes)
  - [ ] /query ([ ] all status codes)
    - [X] body: application/json 
    - [ ] body: application/xml
  - [ ] /query/csv ([ ] all status codes)
    - [X] body: application/json 
    - [ ] body: application/xml
  - [X] /query/poll ([ ] all status codes)

### GET

- [ ] GET ([ ] all status codes)
  - [X] /query ([ ] all status codes)
  - [X] /query/csv ([ ] all status codes)
  - [ ] /query/form/{name}/{version} ([ ] all status codes)
    - [X] tried but problem, see To Do
  - [ ] /query/poll/{queryUuid} ([ ] all status codes)
    - [X] tried but problem, see To Do

### To Do
- GET /query/form/{name}/{version} has almost no info in API doc - how to handle that?
- For GET /query/poll/{queryUuid}: needs poll POST, which is throwing error itself. test POST again with newer version before building GET test.