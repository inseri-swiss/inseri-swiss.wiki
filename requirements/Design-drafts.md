# Architectural Design

> rework is needed
## In General
* Yellow components require self implementation in terms of programming.
* Note that each compoment requires certain amount of configuration.
## Jupyter Draft
In this design draft, the big jupyter ecosystem is embraced and utilized. The main idea is to turn jupyter notebook/lab into static web pages and to attach a citeable identifier on these web pages. Each jupyter notebook/lab is turned into container image, so that a jupyter server can be started on demand. There is a launch button to start a jupyter server on each dataset page. As an incentive for joining inseri.swiss, GPU-powered jupyter server are only available for members. To enable search functionality and dataset creation, a separate SPA website is still needed. Background workers are needed for at least 2 tasks. The first task is to create container image and the 2nd task is to generate webpages. Ideally 2nd task is done with the newly created container image because it has all the necessary dependencies. (Or it should be done in an isolated environment to avoid dependencies conflicts. )
![jupyter draft](requirements/jupyter_draft.png)

## Custom Docker Draft
In this draft, the researcher is able to write textual content and executable content combined. In order to properly reproduce the executable content, the researcher has first to specify manually which programming language version and dependencies are used. For that entire process of authoring content and specifiying details, multiple UI screens are needed. Docker Controller is a self-built implementation which handles the workflows of setting up, running and returning values of individual code blocks. It communicates per Docker API to Docker engine.
![custom docker draft](requirements/custom_docker_draft.png)
