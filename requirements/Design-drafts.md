# Architectural Design

![stack](requirements/technologyStack.png)
![stack](requirements/technologyStack2.png)

## Current Codebase

-   pros
    -   more control in software dev
-   cons
    -   bad UI/UX
    -   change to opensource DB
    -   to install/update a plugin, the web application needs to be rebuilt and redeployed

## New Codebase

-   pros
    -   better UI/UX
    -   more control in software dev
    -   use the latest libraries and deploy most recent security fixes
    -   better separation between inseri core and inseri apps
-   cons
    -   to install/update a plugin, the web application needs to be rebuilt and redeployed

## Wordpress Plugin

-   pros
    -   good UI/UX
    -   huge numbers of external plugins
    -   custom themes
    -   installing/updating plugins without restarting the application
    -   behaviours of existing plugins can be extended
    -   overall less code to maintain
-   cons
    -   wait for latest libraries (like react) or security fixes
    -   must adhere to wordpress api (less control)
    -   little bit more work for scientific software developer
