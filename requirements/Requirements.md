## Actors
* researcher (publisher):
    * researcher publishes quantitative data with interactive widgets
* scholar (consumer): 
    * finds data
    * tweaks parameters and re-runs the code
    * modifies code and re-runs the code

## Non-functional requirements
* How many concurrent users are expected?
* How long can a code run (on server-side)?
    * for free: max 1s
* How many times can code be invoked (on server-side)?
    * for free: 5x within 30min

## User stories overview
- Code Block
    - write code
    - define output as diagram
    - assign to runtime context
    - define parameters (values which can be tweaked through web UI)
- Runtime Context - Python Server
    - define files that are included
    - define programming version
    - define dependencies
    - define external input (external api)
- Dataset
    - create dataset
    - specify metadata
    - choose license
    - update version
    - view DOI
    - publish dataset
    - declare runtime contexts
    - write description using markdown
    - write description using latex
- File Repository
    - upload file
    - replace file
    - delete file
- User Management
    - login with email
    - login with ORCID
    - login with switch eduid
- Runtime Context - Python Browser
    - run python in browser


## Domain model
![domain model](requirements/domain-model.png)
