# Modify data

## Workflow

* Module:
    * `dfirtrack_config.views.workflow`
* Version: _v1.2.1_ or above

### What it is good for

Workflows are used to create one or more standardized sets of artifacts and / or tasks for systems.
This is intended to avoid having to do this manually each time.

### How to use it

Workflows can be applied to systems.
This can be done at several points:

* while creating a single system
* in the single view of a system
* when using the system _creator_
* when using the system _modificator_

### How to configure it

Workflows have a separate view in the main menu where they are created.
For each workflow, it is possible to define one or more artifacts and / or tasks.

## Modificator

* Module:
    * `dfirtrack_main.modificator.system_modificator.system_modificator`
* Version: _v1.2.0_ or above

### What it is good for

The _modificator_ is designed to modify multiple systems at once.
Only the attributes for a change are available, for which it also makes sense to change them for several systems at once.
At the same time, it is possible to set how existing values are to be handled.
**Important:** The values for _systemstatus_ and _analysisstatus_ are changed in any case.

### How to use it

You can find the modificator in the systems list page at the button "Modificator".
Select the systems you want to change.
Edit the rest of the data as it is needed.
After hitting "Save" button the systems will be modified.
You certainly have to refresh the browser until the task is finished because it is asynchronously executed by _Q Cluster_.
