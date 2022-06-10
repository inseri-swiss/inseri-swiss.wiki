## Inseri's primary goals
* to build frontend easily
* to publish scientific software online in following ways:
    * open
    * citable
    * executable
* so that software can be re-used by any researcher effortlessly
* to combine softwares (e.g. available via web services) 
* to facilitate binding of external data sources globally available
* to facilitate bindings of local data
* to visualize quantitative data with charts
* practical reproducibility: enabling others to reproduce results without difficulty [2]

## Use cases
1. Data analysis / simulation via accessible web services (on the backend)
1. Interactive online tool via visualization components (on the frontend)
1. Data reuse and integration with other data sources via the public available RESTful API from the data provider
1. Creation of own website for research output to complement the traditional output, i.e. the publication pdf
## Open-Access aim [1]:
* to make scholarly literature **freely accessible** and **reusable** for everyone
* that is, free of charge and, as far as possible, **free of technical** and **legal barriers**

## Actors - TODO: not clear enough. It should be related to the primary goals and the visitor / user is generally a researcher.
* scientific software developer:
    * creates a web component wrapping the own software so that it is accessible through web
* researcher:
    * does research using components
    * connects to external data source
    * connects to local data source
    * transforms the incoming data from data source
    * visualizes the research output using charts
* visitor (unregistered): 
    * finds research publication
    * tweaks parameters and re-runs the code with limited computing power
    * modifies code and re-runs the code with limited computing power
* user (registered)
    * tweaks parameters and re-runs the code
    * modifies code and re-runs the code

## User stories overview
MVP Phase:
1. user logs in with email 
1. user creates project
1. user deletes project
1. user creates page
1. user duplicates existing page
1. user re-arranges pages
1. user edits page
1. user saves page
1. user deletes page
1. user publishes project
1. user previews page
1. user uploads local files (only small<10 MB)
1. user creates new simple http data source
1. user adds new apps with drag & drop on the page
1. user adds the emitted events/outputs from other apps with drag & drop on the page
1. user adds data source / file as input with drag & drop on the page
1. user re-arranges the apps
1. user re-sizes the apps
1. user views dataflow
1. user writes python code for data transformation
1. visitor see list of published projects

2nd Phase:
1. user logs in with switch eduid 
1. user exports any public project
1. user imports project from the export
1. user publishes project with versioning
1. user uploads local files (large>10 MB)
1. user adds new specific external data source (like iiif,sparql, ...)
1. visitor browses published projects using filter and sort options
1. visitor exports a published project
1. visitor registers new account
1. visitor views dataflow


## References
* [1] [open access network](https://open-access.network) 
* [2] [binder 2.0](https://www.youtube.com/watch?v=KcC0W5LP9GM) youtube video by Enthought
