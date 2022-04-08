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
* [Microservice](https://martinfowler.com/articles/microservices.html)
    * Inseri uses this design pattern
    * to provide multiple programming versions is difficult
    * if one instance is run per programming language, this instance will be polluted with dependencies or dependency conflicts can occur.
* Docker container
    * Docker offers [Web API and Python/GO SDK](https://docs.docker.com/engine/api/)
    * it requires a custom implementation so that
        * a base image is fetched
        * dependencies are installed
        * source code is executed once
        * the result is returned
    * Podman can be run rootless
* Webassembly
    * enables to execute low-level code across different browsers
    * howevere, not every programming language can be run with webassembly
    * with Pyodide, python code can be run on browser
        * only some python packages with C-dependency are prebuilt (see [here](https://pyodide.org/en/stable/usage/packages-in-pyodide.html#packages-in-pyodide))
        * otherwise only pure python wheeled package can be used
* Jupyter Project
    * enables to tell computational narrative, where the code is embedded in the story
    * it supports many programming languages
    * has big ecosystem
    * JupyterLab/Jupyter Notebook requires a server instance in background (even if it's used locally)
    * JupyterHub/BinderHub
        * enables to spawn multiple computational environments (aka server instances)
        * can be used without any technical setup
        * ideally for companies, classrooms, research-lab
        * mybinder.org turns git repo into publicly spawnable server instance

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
