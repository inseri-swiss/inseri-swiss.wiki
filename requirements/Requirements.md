## Inseri's primary goals
* to build frontend easily
* to publish scientific software online in following ways:
    * open
    * citable
    * executable
* so that software can be re-used by any researcher effortlessly
* to combine softwares
* to facilitate binding of external data sources
* to visualize quantitative data with charts
* practical reproducibility: enabling others to reproduce results without difficulty [2]
## Open-Access aim [1]:
* to make scholarly literature **freely accessible** and **reusable** for everyone
* that is, free of charge and, as far as possible, **free of technical** and **legal barriers**

## Actors
* scientific software developer:
    * creates a web compoment wrapping the own software so that it is accessible through web
* reseacher:
    * does research using components
    * connects to external data source
    * transforms the incoming data from data source
    * visualizes the research output using charts
* visitor (unregistered): 
    * finds research publication
    * tweaks parameters and re-runs the code with limited computing power
    * modifies code and re-runs the code with limited computing power
* user (registered)
    * tweaks parameters and re-runs the code
    * modifies code and re-runs the code

## [Draft 3] User stories overview
1. user logs in with email 
1. user logs in with switch eduid [optional] Andrei: Not optional - a must
1. user creates project
1. user archives project
1. user exports project - Andrei: should we allow any public project to be exported? - This can be handy to easily reuse (by importing) any public project
1. user imports project from the export - Andrei: new item - the ids are updated - should I move it down?
1. user deletes project
1. user creates page
1. user duplicates existing page
1. user re-arranges pages
1. user edits page
1. user deletes page
1. user publishes project/page (not sure which one?) Andrei: - Always a project. The permission is at the project level. A published project has also the data somehow accessible (we can see it in the dataflow). By exporting it one can have direct access.
1. user previews page
1. user uploads files
1. user adds new external data source
1. user adds new apps with drag & drop
1. user re-arranges and re-sizes the apps - Andrei: small update
1. user views dataflow
1. user adds data source / file as input with drag & drop 
1. user writes python code for data transformation
1. visitor browses (filter and sort) published projects
1. visitor exports a published project - Andrei: new item
1. visitor registers new account
1. visitor views dataflow


## [Draft 2] User stories overview
* US1: actor logs in with email 
* US2: actor logs in with switch eduid [optional]
* US3: actor logs in with ORCID [optional]
* US4: actor creates plain dataset
* US5: actor creates dataset using git repository [optional]
* US6: actor uploads files
* US7: actor chooses license for description and data
* US8: actor chooses license for software code
* US9: actor specifies metadata
* US10: actor writes description text
* US11: actor visualizes static data with charts 
* US12: actor visualizes code output with charts 
* US13: actor publishes dataset
* US14: actor updates dataset version
* US15: visitor searches for any dataset
* US16: visitor finds the dataset with search engines
* US17: visitor copies a citable identifier of the dataset
* US18: visitor runs the code and see the result
* US19: visitor tweaks parameters and runs the code
* US20: visitor modifies code and runs the code

## [Draft 1] User stories overview (too implementation-specific)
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

## References
* [1] [open access network](https://open-access.network) 
* [2] [binder 2.0](https://www.youtube.com/watch?v=KcC0W5LP9GM) youtube video by Enthought
