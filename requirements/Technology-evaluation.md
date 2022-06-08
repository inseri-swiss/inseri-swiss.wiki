## Technology Categories
* Backend: application which runs on server-side and handles business logic
* Frontend: application that renders UI elements
* Runtime: runtime platform for executing diverse programming languages
* Storage: service that stores large file as single object
* Container Registry: software that manages docker images
* Job Scheduler: processes heavy tasks with a pool of workers asynchronously
* PID: Persistent identifier (PID) is a long-lasting reference to a document, file or webpage which is suitable for citation.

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
* [Hyrax](https://github.com/samvera/hyrax)/[Hyku](https://github.com/samvera/hyku)
    * it is built using ruby on rails
    * it uses apache solr as full-text search engine
    * it is built on top of [Samvera](https://samvera.org/samvera-open-source-repository-framework/)
    * good documentation
    * it used mainly by [American Universities/institutions](https://samvera.org/samvera-open-source-repository-framework/applications-demos/)
* [Dataverse](https://github.com/IQSS/dataverse)
    * it is built using Java
    * it used by [Harvard](https://dataverse.harvard.edu/) and more
    * good [documentation](https://guides.dataverse.org/en/latest/developers/index.html)
    * it uses apache solr as full-text search engine
    * low unit test coverage 19%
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
* Serverless platform / FAAS (function as a service) on k8s
    * think of AWS lambda λ
    * [article](https://www.cncf.io/blog/2020/04/13/serverless-open-source-frameworks-openfaas-knative-more/) for comparison
    * [openfaas](https://www.openfaas.com/)
    * [OpenWhisk](https://openwhisk.apache.org/)
    * [Knative](https://knative.dev/docs/)
* Webassembly
    * enables to execute low-level code across different browsers
    * however, not every programming language can be run with webassembly
    * with [Pyodide](https://pyodide.org), python code can be run on browser
        * only some python packages with C-dependency are prebuilt (see [here](https://pyodide.org/en/stable/usage/packages-in-pyodide.html#packages-in-pyodide))
        * otherwise only pure python wheeled package can be used
* [Jupyter Project](https://jupyter.org/)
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

### Rendering Types
* References [Gatsby Guide](https://www.gatsbyjs.com/docs/conceptual/rendering-options/), [Nextjs Guide](https://www.youtube.com/watch?v=eMwTEo6AjDc), [Vuejs Guide](https://vuejs.org/guide/scaling-up/ssr.html)
* CSP: client-side rendering
    * initial load is slow
    * but subsequent interaction is fast because only needed content is loaded instead of loading entire website structure
    * suboptimal for SEO because not all web crawlers are able to render SPA
* SSR: server-side rendering
    * initial content is faster visible
    * it requires some computation power on server-side 
    * the pages are rendered on each request
    * ideally suited for dynamic content to display the most recent comment
    * improved SEO because search engine crawlers direclty see the fully rendered page
    * improved [Core Web Vitals](https://web.dev/vitals/) metrics
* SSG: static site generation
    * content are served in the fastest way
    * the pages are rendered once at build time
    * ideally suited for static content such as blogpost
    * improved SEO because search engine crawlers direclty see the fully rendered page
    * improved [Core Web Vitals](https://web.dev/vitals/) metrics
    * each change on website structure requires to rebuild the pages
    * build time
        * ~ 50ms per page
        * 1000 pages in ~ 50s
        * 1 million pages in ~ 14h
        * Zenodo has 2.4 million public records
* DSG / ISR
    * Gatsby-specific implementation: [DSG](https://www.gatsbyjs.com/docs/conceptual/rendering-options/#deferred-static-generation-dsg) deferred static generation
    * nextjs-specific implementation: [ISR](https://vercel.com/docs/concepts/next.js/incremental-static-regeneration) incremental static regeneration
    * a remedy for long build time with large no. of pages
    * page is built once on request
    * it makes the recent changes much sooner available without the need to rebuilt the entire website
    * ISR uses [stale-while-revalidate](https://www.atatus.com/blog/next-js-incremental-static-regeneration/) caching mechanism. That means, the first visitor receives still the stale/old page and then build is triggered. Only 2nd visitor receives the newly generated page

### Frameworks
* single-page application (SPA)
    * such as Angular / React / Vuejs
    * CSR
* higher-level frameworks
    * such as Nextjs / Gatsbyjs / Nuxtjs
    * optimized SSR, SSG
* pure SSG
    * such as [Sphinx](https://www.sphinx-doc.org/en/master/), [MkDocs](https://www.mkdocs.org/), [Docusaurus](https://docusaurus.io/)
* [Jupyter Voilà](https://github.com/voila-dashboards/voila)
    * SSG
    * transforms Jupyter notebooks into web applications
    * [examples](https://voila-gallery.org/)
    * it still requires Jupyter server
* [Jupyterbook](https://jupyterbook.org/)
    * it is SSG and not a service like gitbook
    * it uses Sphinx as SSG
    * it is not part of jupyter community
    * it turns jupyter notebook to static web pages
    * executable content can be embedded into content through [various techniques](https://jupyterbook.org/content/executable/index.html)
    * [executable code cell](https://jupyterbook.org/interactive/thebe.html)
        * it is an experimental feature
        * it still requires Jupyter server
    * customization
        * since jupyterbook is just [distribution of sphinx](https://jupyterbook.org/explain/sphinx.html), it can be extended with [sphinx extension](https://www.sphinx-doc.org/en/master/usage/extensions/index.html)
        * to change visual design, custom theme must be selected such as `quantecon_book_theme` or [sphinx-book-theme](https://github.com/executablebooks/sphinx-book-theme/)
* [Webcomponents](https://www.webcomponents.org/introduction)
    * Framework Agnostic
* [Dash](https://plotly.com/dash/)
    * Built on top of Plotly.js, React and Flask
* [R-shiny](https://shiny.rstudio.com/)
* [React & Pyodide](https://blog.pyodide.org/posts/react-in-python-with-pyodide/)
    * how to write a react app with python

### noteworthy libraries/references
* [Plotly](https://plotly.com/python/)
* [Bokeh](https://docs.bokeh.org/en/latest/)
* [js grids](https://bashooka.com/coding/10-best-javascript-grid-layout-libraries/)
    * [Muuri](https://muuri.dev/): dragable, auto-adjusting grid
* [D3 Gallery](https://d3-graph-gallery.com/) charts created with D3.js
* [Network Graph](https://bl.ocks.org/emeeks/f2f6883ac7c965d09b90) How to create interactive network graph
* [Vega](https://vega.github.io/vega/): visualization specification
    * [Vega lite](https://vega.github.io/vega-lite/examples/): more concise, declarative JSON syntax

## Storage Technologies
* diverse cloud service: [AWS S3](https://aws.amazon.com/s3/), [Azure Files](https://azure.microsoft.com/en-us/services/storage/files/#overview)(no support for S3-protocol) , [Google cloud storage](https://cloud.google.com/storage) (indirectly supports S3-protocol)
* [switch object storage](https://help.switch.ch/engines/documentation/object-storage/) is S3-compatible
* [minio](https://min.io/) can be run locally and supports S3-protocol
* openstack [swift](https://docs.openstack.org/swift/latest/s3_compat.html) supports S3-protocol

### Conclusion
As long as we develop against S3 protocol, we can seamlessly change between different storage services.

## Container Registry Technologies
* Github/Gitlab container registry
    * free
    * however, it is designed to store repo-related images
* Docker Hub: [free tier](https://www.docker.com/pricing/)
    * 100 pulls per 6 hours for anonymous users
* Google Container Registry, Azure Container Registry, AWS Elastic Container Registry
    * better pricing
* [Docker registry](https://hub.docker.com/_/registry)
    * self-hosted
* [Habor](https://goharbor.io/)
    * self-hosted
    * cncf graduated project
    * vulnerability scanning
    * and much more features
* [Quay](https://www.projectquay.io/)
    * self-hosted
    * poor documentation
    * developed by Red Hat

## Job Scheduler Technologies
* [Jenkins](https://www.jenkins.io/)
    * protocol is lanugage-agnostic
* [Celery](https://docs.celeryq.dev)
    * used with RabbitMQ and Redis
    * protocol is lanugage-agnostic
* [RQ](https://python-rq.org/)
    * used with Redis
    * python-specific

## PID Technologies
open questions
* [x] do metadata play big role? (for harvesting?)
    * according Florian from UB UZH, the metadata of digital object can already be found in the catalogue. That's why he considers that metadata in PID are complementary. (for full conversation ask Aru)

[DOI](https://support.datacite.org/docs/doi-basics): digital object identifier
* based on [handle system](https://en.wikipedia.org/wiki/Handle_System)
* format `https://doi.org/10.5281/zenodo.6466120`
    * proxy `doi.org`:
        * it is not part of DOI specification
        * however, it's recommended to display as permalink
    * prefix `10.5281`: 
        * is namespace
        * one prefix per repository
    * suffix: `zenodo.6466120`
        * case-insensitive
        * it can be almost any string
* for data DOI: datacite.org: [pricing](https://datacite.org/feemodel.html)
* ISO standard and well-established

[ARK](https://arks.org/about/): archival resource key
* format `https://n2t.net/ark:/12148/btv1b8449691v/f29`
    * NMA: Name Mapping Authority `n2t.net` 
        * resolver
    * NAAN: Name Assigning Authority Number `12148`
        * unique identifier of the organization
    * Name: `btv1b8449691v` 
        * for the object
    * Shoulder: `bt`
        * sub-namespace 
        * for further subdivisions
    * Qualifier: `f29`
        * optional
        * to access hierarchical subcomponents
        * to access variants (versions, languages, formats)
* metadata
    * add at end `??` to see metadata
    * `https://n2t.net/ark:/67531/metadc107835/??`
* [suffix-passthrough](https://n2t.net/e/suffix_passthrough.html)
    * suffix is kept
    * from `http://n2t.net/ark:/12345/x98765/study92/location18/day96.xlsx`
    * to `http://datazoo.example.com/carbon288/study92/location18/day96.xlsx`
* hyphens `-` are ignored
    * from `ark:/12345/141e86dc-d396-4e59-bbc2-4c3bf5326152`
    * becomes `ark:/12345/141e86dcd3964e59bbc24c3bf5326152`
* References:
    * [ARK Identifiers FAQ](https://wiki.lyrasis.org/display/ARKs/ARK+Identifiers+FAQ)
    * [ARKetype](https://vimeo.com/505177383)
