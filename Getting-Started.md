
## Required Eclipse
* [Eclipse Luna SR2](https://www.eclipse.org/downloads/packages/eclipse-ide-eclipse-committers-442/lunasr2)

## Installation from update site

#### Composite Update site

* EMDW-MC and Runtime composite update site
  * Update site: ```http://static.incquerylabs.com/projects/ericsson/milestones/latest/```
  * Username/password: **ericsson/ericsson2015**
  * Select and install the **EMDW** category
  * CI update site: ```http://static.incquerylabs.com/projects/ericsson/emdw-ci/```
    * ***Warning:*** while we work hard to keep the CI build usable at all times, you may run into installation and usability issues!
* Categories:
  * EMDW: Installs the core EMDW-MC and EMDW Runtime features and all of their essential requirements.
  * EMDW Developer Features: Includes a full-featured version of the EMF-IncQuery SDK, the VIATRA Tranformation API, CDT and the CUTE C++ testing framework. 

![Update site selection](./images/installFromUpdateSite.png)

Some security warnings may appear regarding unsigned content, this is normal for Eclipse plugins not provided by Eclipse.org, just click OK. In addition, accept all licenses as well.

After the installation has completed and Eclipse has restarted, you should see the new features in the installation details window and in the `Installation history`.

![Installation History](./images/installationHistory.png)

## Following steps
 
* For more information about **EMDW-MC features** visit the [EMDW-MC user guide](https://github.com/IncQueryLabs/EMDW-MC/wiki/User-Guide)
* For more information about **EMDW-Runtime features** visit the [EMDW-Runtime wiki](https://github.com/IncQueryLabs/EMDW-Runtime/wiki) 

