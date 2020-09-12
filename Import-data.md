# Import data

## System creator

* Module:
    * `dfirtrack_main.creator.system_creator.system_creator`
* Example file:
    * `example_data/dfirtrack_main_creator_system_creator_system_creator.txt`
* Version: _v0.1.4_ or above

### What it is good for

This _creator_ creates a bunch of systems with same subset of properties (but of course different host names / system names).
It is useful for creating a lot of similar systems without the need of generating them by hand.
If you also have IPs for the systems use the importer below.

### How to use it

You can find the creator in the systems list page at the button "Creator".
Copy the content of the file (this file is strictly speaking just a list of system names) to the text field.
Edit the rest of the data as it is needed.
After hitting "Save" button the systems will be created.
You certainly have to refresh the browser until the task is finished because it is asynchronously executed by _Q Cluster_.

## System file importer (CSV)

* Modules:
    * `dfirtrack_main.importer.file.csv_config_based.system`
    * `dfirtrack_main.importer.file.csv_form_based.system`
    * `dfirtrack_config.importer.file.csv_config_editor.system_importer_file_csv_config_based_config_view` (configuration)
    * `dfirtrack_config.importer.file.csv_config_editor.system_importer_file_csv_form_based_config_view` (configuration)
* Example files:
    * `example_data/dfirtrack_main_importer_file_csv_system__valid.csv`
    * `example_data/dfirtrack_main_importer_file_csv_system__invalid.csv`
* Version: _v0.4.0_ or above

### What it is good for

This _importer_ imports a bunch of systems with same subset of properties (but of course different host names / system names) through a CSV file.
In addition to the creator mentioned above an optional IP per system may be provided.
So you are able to create a lot of similar systems with their IPs without the need of generating them by hand.
_The possibility of provisioning other attributes through CSV file is planned for the future._

On the one hand you may choose to provide other attributes during each run through the web interface (_Form-based_).
This makes sense if you need to use different attributes every time.

[[graphics/01_csv_importer_all.png]]

On the other hand there is the possibility to set the attributes via configuration (_Config-based_), if they remain the same with every upload.
So you only have to upload the file and everything else happens automatically.

[[graphics/02_csv_importer_none.png]]


### How to use it

You can find the importer in the systems list page at the button "Import systems via CSV".
After hitting "Save" button the systems will be created.

There are two example files.
As the names suggest one file contains legit data for testing.
The other file is intended to show file format evaluating capabilities of DFIRTrack.

### How to configure it

Simply press the button with the wrench right next to the importer button.
The configuration should be self-explanatory.
