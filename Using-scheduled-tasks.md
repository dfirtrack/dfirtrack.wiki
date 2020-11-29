# Using scheduled tasks

For functions for which automation makes sense, functions are created in the course of development that allow automation via _Scheduled tasks_ by Django Q.
How these are set up using the admin view after creating an administrative user is described below.

[[graphics/41_scheduled_tasks_add.png]]

## Status overview

* Modules:
    * `dfirtrack_config.views.statushistory.statushistory_save_cron`
* Version: _v0.4.5_ or above

### What it is good for

Statushistory entries may created / saved manually or on a regular basis.
For automatic creation of statushistory entries use this function.

### How to use it

In Django admin page navigate to _Django Q_ and _Scheduled tasks_.

Create a new scheduled task calling the function `dfirtrack_config.views.statushistory.statushistory_save_cron`.
Choose the time as you prefer, e. g. one time a day.

[[graphics/42_scheduled_tasks_status.png]]
