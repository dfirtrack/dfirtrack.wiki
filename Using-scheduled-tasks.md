# Using scheduled tasks

For functions for which automation makes sense, functions are created in the course of development that allow automation via _Scheduled tasks_ by Django Q.
How these are set up after creating an administrative user is described below.

**Important:** an user with _Superuser status_ is required for creating _Scheduled tasks_.

## Status overview

* Modules:
    * `dfirtrack_config.views.statushistory.statushistory_save_cron`
* Version: _v0.4.5_ or above

### What it is good for

Statushistory entries may created / saved manually or on a regular basis.
For automatic creation of statushistory entries use this function.

### How to use it

You can find a button "Create scheduled task" with a clock icon on the status page.

This will open a new tab for a new scheduled task form pre-filled with the required function `dfirtrack_config.views.statushistory.statushistory_save_cron`.
Choose the time as you prefer, e. g. one time a day.
