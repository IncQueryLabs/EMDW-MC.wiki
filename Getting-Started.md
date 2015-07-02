
## Required Eclipse:
* [Eclipse Luna SR2 Modeling](https://www.eclipse.org/downloads/packages/eclipse-modeling-tools/lunasr2)

## Installation from update sites
Username/password: ericsson/ericsson2015

### EMDW-MC Update Site
* [EDMW-MC CI update site](http://static.incquerylabs.com/projects/ericsson/emdw-mc-ci/)
  * Select and install the EMDW category
* Categories:
  * EMDW: Installs the core EMDW-MC features and all of their essential requirements.
  * EMDW Developer Features: Includes a full-featured version of the EMF-IncQuery SDK and the VIATRA Tranformation API.

#### Composite Update site
If you want to install [EMDW-Runtime](https://github.com/IncQueryLabs/EMDW-Runtime) as well:

* Use the [EMDW-MC and Runtime composite update site](http://static.incquerylabs.com/projects/ericsson/emdw-ci/)
  * Select and install the EMDW category
* Categories:
  * EMDW: Installs the core EMDW-MC and EMDW Runtime features and all of their essential requirements.
  * EMDW Developer Features: Includes a full-featured version of the EMF-IncQuery SDK, the VIATRA Tranformation API, CDT and the CUTE C++ testing framework. 

* For more information about EMDW-Runtime features visit the [EMDW-Runtime wiki page](https://github.com/IncQueryLabs/EMDW-Runtime/wiki) 

## Source installation

### Self serve

Install the following dependencies:
* [Papyrus 1.0](http://download.eclipse.org/modeling/mdt/papyrus/updates/releases/luna)
  * Select `Papyrus UML SDK` (1.0.2 requires Luna SR2)
* [Xtend 2.8](http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/)
  * Select `Xtend IDE`
* [IncQuery 1.0](http://download.eclipse.org/incquery/updates/integration)
  * Select `EMF-IncQuery SDK (Incubation)`
* [VIATRA 0.7](http://download.eclipse.org/viatra2/emf/updates/integration)
  * Select `VIATRA EMF Engine`

Clone & import this repo

### Using Oomph

* Open `https://github.com/IncQueryLabs/EMDW-MC/raw/master/releng/com.incquerylabs.emdw.setup/EMDW-MC.setup` and once it loaded, copy your personal access link.
* Use the Oomph Installer
  1. Select **Eclipse Standard** on the Product page
  1. Select **Github.com** in the Project Catalog
  1. Click the **Add user projects** button (green :heavy_plus_sign:) and insert the link into the dialog.
  1. Double click on the new `<User>/EMDW-MC` entry to add it to the list of selected projects.
  1. On the **Variables** page, don't forget to select the Git URIs based on your access (Git read/write only if your SSH keys are correctly set up).
* When the new Eclipse starts, click on the rotating arrows on the bottom right to see if the bootstrap tasks execute successfully.