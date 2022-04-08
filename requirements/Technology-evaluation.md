## Technology Categories
* Backend: application which runs on server-side and handles business logic
* Frontend: application which runs on client-side/browser and renders UI
* Runtime: runtime platform for executing diverse programming languages
* Object Storage: service that stores file as single object
* Search Engine: software that offers full-text search

## Backend Technologies
* [Dryad](https://github.com/CDL-Dryad/dryad-app)
    * it is used by datadryad.org
    * backend is built using ruby on rails
    * frontend is mix of server-side ruby and react
    * it uses self-developed [stash](https://github.com/CDLUC3/stash) framework for storing and sharing research data 
        * somehow further development / maintenace is unclear
    * it uses apache solr as full-text search engine
    * it saves on [Merritt](https://merritt.cdlib.org/), which is digital preservation repository by University of California Curation Center (UC3)
    * average documentation [see docs](https://github.com/CDL-Dryad/dryad-app/tree/main/documentation)
* [Invenio Framework](https://inveniosoftware.org/products/framework/)
    * it is used by zenodo.org, edudoc.ch, and [more](https://inveniosoftware.org/showcase/)
    * is built using flask and python
    * as database, postgresql or mysql can be used
    * it uses elasticsearch for full-text search
    * it is very modular
    * good documentation, [see docs](https://invenio.readthedocs.io/en/latest/index.html)
* [Zenodo](https://github.com/zenodo/zenodo)
    * it is uses Invenio framework
    * frontend is server-side rendered
* [SWISSUbase](https://www.swissubase.ch/en/)
    * the source code is closed 
    * is built using flask and python

### Conclusion
Dryad is built using Ruby on Rails and no one within the team has experience with the programming language ruby. Furthermore, Dyrad seems to be a specific implementation for UC3 because it uses Merritt to store.

Invenio framework is used by many other projects and is built very modular. In addition, is uses python as programming language.

## Runtime Technologies
* Microservice
* Docker / Podman 
* Webassembly
    * Pyodide
* Jupyter Project
    * jupyterHub / BinderHub

## Frontend Technologies
* Angular / React
* Nextjs / Gatsbyjs
* Jupyter Voilà
* Jupyterbook

## Object Storage Technologies
* cloud service
    * AWS S3, ...
* switch object storage
* minio
