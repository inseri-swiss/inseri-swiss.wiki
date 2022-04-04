## Actors
* researcher:
    * researcher publishes quantitative data with interactive widgets
* scholar: 
    * finds data
    * tweaks parameters and re-runs the code
    * modifies code and re-runs the code

## Non-functional requirements
* How many concurrent users are expected?
* How long can a code be run (on server-side)?
    * for free: max 1s
* How many times can code be run (on server-side)?
    * for free: 5x within 30min
    
## User stories overview
- Diagram
    - configure line chart
    - configure bar chart
    - configure pie chart
- Runtime Context - Python Server
    - define files that are included
    - define main code file
        - (only main code file can be modified for re-run)
    - define programming version
    - define dependencies
    - define parameters (static values which can be tweaked)
    - define external input (external api)
    - choose output as diagram
- Dataset
    - create dataset
    - specify metadata
    - choose license
    - update version
    - view DOI
    - publish dataset
    - declare runtime contexts
- File Repository
    - upload file
    - replace file
    - delete file
- User management
    - login with email
    - login with ORCID
    - login with switch eduid
- Client-side Computing
    - run python in browser
