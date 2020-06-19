# Export data

To support reporting all systems can be exported to spreadsheets (all systems in one spreadsheet) or markdown files (one file per system).
You can separately decide for every system whether an export should take place or not which comes in handy for systems that are not "report-ready".
Spreadsheet and markdown exporter are activated by default for every system.

[[graphics/26_spreadsheet_exporter.png]] [[graphics/33_markdown_exporter.png]]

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

## Markdown exporter

* Modules:
    * `dfirtrack_main.exporter.markdown.domainsorted.domainsorted`
    * `dfirtrack_main.exporter.markdown.systemsorted.systemsorted`
* Version: _v0.1.4_ or above

### What it is good for

This module exports plain text files in markdown format.
This is either done sorted by domain or in a plain folder structure.
Intention is to get a web-based project documentation for use with [MkDocs](https://github.com/mkdocs/mkdocs).

[[graphics/31_markdown_exporter.png]] [[graphics/32_markdown_exporter.png]]

### How to use it

You can find both options in the systems list page.
There is one button "Export sorted by domain" and one button "Export sorted by system".
Just press the button and the markdown files will be created.
There is no waiting time because the task is asynchronously executed by _Q Cluster_.

Note that with every execution of the exporter the whole systems directory will be cleaned and newly written.
So adding system reports manually might be a bad idea.
The necessary entries are also made in `mkdocs.yml`.

### How to configure it

Configuration takes place in `dfirtrack.config`.

Only variable that needs to be set is `MARKDOWN_PATH`, which expects an absolute path to a markdown project.
If [Ansible](https://github.com/stuhli/dfirtrack/wiki/Ansible) was used to deploy DFIRTrack, an instance of markdown project is also created on the server.
