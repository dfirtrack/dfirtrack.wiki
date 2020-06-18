# Export data

## Spreadsheet exporter (CSV)

* Module: `dfirtrack_main.exporter.spreadsheet.csv.system`
* Version: _v0.3.3_ or above

### What it is good for

As the name suggests, it creates a spreadsheet with all systems in CSV format.

### How to use it

You can find the exporter in the systems list page at the button "Export CSV".
Just press the button and the file will be created.
The time to wait depends on the number of systems.

[[graphics/21_spreadsheet_exporter.png]]

### How to configure it

Configuration takes place in `dfirtrack.config`.

Here you can define which system attributes will be added to the spreadsheet.
Of course the system name is mandatory.
The configuration is the same as below and shares the variables with the XLS spreadsheet exporter.

[[graphics/22_spreadsheet_exporter.png]]

## Spreadsheet exporter (XLS)

* Module: `dfirtrack_main.exporter.spreadsheet.xls.system`
* Version: _v0.3.3_ or above

### What it is good for

As the name suggests, it creates a spreadsheet with all systems in XLS format.

### How to use it

You can find the exporter in the systems list page at the button "Export XLS".
Just press the button and the file will be created.
The time to wait depends on the number of systems.

[[graphics/23_spreadsheet_exporter.png]]

### How to configure it

Configuration takes place in `dfirtrack.config`.

Here you can define which system attributes will be added to the spreadsheet.
Of course the system name is mandatory.
The configuration is the same as above and shares the variables with the CSV spreadsheet exporter.

In addition there is the possibility to export worksheets for some system attributes.
This can be helpful if the target audience needs explanations (aka notes) about the attributes.

[[graphics/24_spreadsheet_exporter.png]]

This is possible for:

* Systemstatus
* Analysisstatus
* Reasons
* Recommendations
* Tags

Note that only separate worksheets are exported for the attributes that are also selected for export in the spreadsheet.
Also there has to exist at least one instance of the attribute.

[[graphics/25_spreadsheet_exporter.png]]
