# Language reference
 The first steps to get along with the language is to check its [language reference](https://github.com/IncQueryLabs/EMDW-MC/raw/master/rAlf_Reference_Manual_1_0_final.pdf). However, anybody familiar with Java or C++ can get along with the language quite easily.

# rALF editing

## Installation

* Open the EMDW update site: ```http://static.incquerylabs.com/projects/ericsson/emdw-common-ci/```
* Download the _Reduced Alf Language SDK feature_

![Installation](./images/rALF-installation.png)

## Using rALF

rALF can be used three different ways:

1. It is integrated into the Properties view of OpaqueBehaviour instances.
2. Text files with ralf extension can be edited. In this mode, UML references cannot be used (only statements and expressions with built-it types).
3. Programmatically, see [[rALF-API-Usage]]

### Integrated editor
Opaque behaviors can be added to a class using the popup menu from the _Model Explorer_ view, and then the created behavior can be edited directly in the _Properties_ view.

![Adding an Opaque Behaviour to a class](./images/rALF-opaque-create-me.png)

An Opaque Behaviour can also be created directly in the 'Properties' view of a State Diagram by adding a new Entry/Exit action for a state.

![Adding an Entry/Exit action to a state](./images/rALF-state-createopaque.png)

With an Opaque Behaviour selected, the _Properties_ view allows the selection of a definition language (use **rALF**), and after that the creation of code.

![Editing an Opaque Behaviour in the Properties View](./images/rALF-opaque-behaviour.png)

## Known issues

* At first run, it is possible that the rich text editor of rAlf is not available right after installation. [Issue 22](https://github.com/IncQueryLabs/EMDW-Common/issues/22) describes two possible workarounds: either create a new OpaqueBehavior with rAlf snippet; or open the Embedded editors preference page of Papyrus.
* The content assist can offer elements that are not applicable at the current location. However, the inserted element should be correctly marked as invalid.
* [Open bugs](https://github.com/IncQueryLabs/EMDW-Common/issues?q=is:open+is:issue+label:"Action+language")