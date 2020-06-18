# Import data

## System creator

* Module: `dfirtrack_main.creator.system_creator.system_creator`
* Example file:
    * `example_data/dfirtrack_main_creator_system_creator_system_creator.txt`
* Version: _v0.1.4_ or above

### What it is good for

This _creator_ creates a bunch of systems with same subset of properties (but of course different hostnames / system names).
It is useful for creating a lot of similar systems without the need of generating them by hand.
If you also have IPs for the systems use the importer below.

### How to use it

You can find the creator in the systems list page at the button "Creator".
Copy the content of the file (this file is strictly speaking just a list of system names) to the text field.
Edit the rest of the data as it is needed.
After hitting "Save" button the systems will be created.
You certainly have to refresh the browser until the task is finished because it is asynchronously executed by _Q Cluster_.

## System file importer (CSV)

* Module: `dfirtrack_main.importer.file.csv.system`
* Example files:
    * `example_data/dfirtrack_main_importer_file_csv_system__valid.csv`
    * `example_data/dfirtrack_main_importer_file_csv_system__invalid.csv`
* Version: _v0.3.4_ or above

### What it is good for

This _importer_ importes a bunch of systems with same subset of properties (but of course different hostnames / system names) through a CSV file.
In addition to the creator mentioned above an optional IP per system may be provided.
So you are able to create a lot of similar systems with their IPs without the need of generating them by hand.
If you do not have IPs for the systems you may use the creator above.

On the one hand you may choose to provide other attributes during each run through the web interface.
This makes sense if you need to use different attributes every time.

[[graphics/01_csv_importer_all.png]]

On the other hand there is the possibility to set the attributes in a config file (`dfirtrack.config`), if they remain the same with every upload.
So you only have to upload the file and everything else happens automatically.

[[graphics/02_csv_importer_none.png]]

_The possibility of provisioning other attributes through CSV file is planned for the future._

### How to use it

You can find the importer in the systems list page at the button "Import CSV".
The default configuration expects the system name to be in the first column (index `0`) and IP address in second column (index `1`).
After hitting "Save" button the systems will be created.

There are two example files.
As the names suggest one file contains legit data for testing.
The other file is intended to show file format evaluating capabilities of DFIRTrack.

### How to configure it

Configuration takes place in `dfirtrack.config`.

Here you can define whether the CSV file has a header or not.
An important choice is whether existing systems should be updated or skipped.
Within the main part, you can determine which column contains the system name and the IP address (note that the index starts with 0 / zero).
Also you can say whether an IP address is contained at all.

[[graphics/11_config.png]]

Within the next section you may choose whether other system-related attributes should be set through the config file (`True`) or the web interface (`False`).

[[graphics/12_config.png]]

The next section is for defining the values for the attributes to be set through the config file.
Very helfpul if you need to apply the same attributes with every upload.
Especially with growing number of systems and you simply add the new ones and leave the existing ones untouched (`CSV_SKIP_EXISTING_SYSTEM = True`).

[[graphics/13_config.png]]
