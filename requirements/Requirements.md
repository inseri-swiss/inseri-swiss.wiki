## Inseri's Primary Goals
* to publish scientific software online in following ways:
    * **open**
    * **citable**
    * **executable**
    * **reproducible**
* so that software can be re-used by any researcher effortlessly
* pratical reproducibility: enabling others to reproduce results without difficulty [2]
## Open Access Aim [1]:
* to make scholarly literature *freely accessible* and *reusable* for everyone
* that is, free of charge and, as far as possible, *free of technical* and *legal barriers*

## Actors
* author:
    * publishes scientific software
    * publishes quantitative data with interactive widgets
* visitor (unregistered): 
    * finds publication
    * tweaks parameters and re-runs the code with limited computing power
    * modifies code and re-runs the code with limited computing power
* user (registered)
    * tweaks parameters and re-runs the code
    * modifies code and re-runs the code

## Non-functional requirements
* How many concurrent users are expected?
* How long can a code run (on server-side)?
    * for free: max 1s
* How many times can code be invoked (on server-side)?
    * for free: 5x within 30min

## [Draft 1] User stories overview (too much implementation-specific)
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


## good resources
* [1] [open access network](https://open-access.network) 
* [2] [binder 2.0](https://www.youtube.com/watch?v=KcC0W5LP9GM) youtube video
