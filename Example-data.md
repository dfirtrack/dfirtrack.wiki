# Playing around with example data

To test some importing features (named "Importers" or "Creators") of DFIRTrack, some files containing example data are delivered.
These files should help you to understand, how some features work.
They should also show you, how formats of files are expected to be (note that there is no complete testing implemented so far for proper format or content in every case).

## Database with example case data

To test DFIRTrack with some data, a test database was created.
The following steps are necessary to import database for using with PostgreSQL.

* login to database management system using `psql`: `$ sudo -u postgresql psql`
* delete already existing database (if necessary, e. g. because of Ansible): `psql> # DROP DATABASE dfirtrack;`
* create clean database: `psql> # CREATE DATABASE dfirtrack;`
* leave `psql`: `psql> # \q`
* import example database `$ sudo -u postgres psql dfirtrack < example_data/dfirtrack_example.sql`
* login to DFIRTrack (web interface) using username "forensics" and password "foobar123!"

## Using example case data in docker container

The following steps are necessary to import the example case database into the docker container:
* close the open database connections by stopping the dfirtrack_app_1 docker container: `$ docker stop dfirtrack_app_1`
* copy the example case databse sql file to the docker container: `$ docker cp example_data/dfirtrack_example.sql dfirtrack_db_1:/dfirtrack_example.sql`
* run a bash prompt inside the docker container of the psql database: `$ docker exec -it dfirtrack_db_1 /bin/bash`
* delete already existing database (if necessary, e. g. because of Ansible): `root: $ dropdb -U dfirtrack dfirtrack`
* create clean database: `root: $ creatdb -U dfirtrack dfirtrack`
* import example database `root: $ psql -U dfirtrack dfirtrack < example_data/dfirtrack_example.sql`
* exit the bash prompt in docker container `dfirtrack_db_1`: `root: $ exit`
* start the dfirtrack_app_1 docker container: `$ docker start dfirtrack_app_1`
* login to DFIRTrack (web interface) using username "forensics" and password "foobar123!"

## Systems creator

### What it is good for

This _creator_ creates a bunch of systems with same subset of properties (but of course different hostnames / system names).
It is useful for creating a lot of similar systems without the need of generating them by hand.
If you also have IPs for the systems use the importer below.

### How to use it

This applies to the module `dfirtrack_main.creator.systems_creator.systems_creator`.
Therefore the corresponding file is also named `dfirtrack_main.creator.systems_creator.systems_creator`.

You can find the creator in the systems list page at the button "Creator".
Copy the content of the file (strictly speaking just a list of system names) to the text field.
Edit the rest of the data as it is needed.
After hitting "Save" button the systems will be created.
You certainly have to refresh the browser until the task is finished because it is asynchronously executed by _Q Cluster_.

## Systems and IPs importer

### What it is good for

This _importer_ importes a bunch of systems with same subset of properties (but of course different hostnames / system names).
In addition to the creator mentioned above an IP per system is provided.
So you are able to create a lot of similar systems with their IPs without the need of generating them by hand.
If you do not have IPs for the systems use the creator above.

### How to use it

This applies to the module `dfirtrack_main.importer.file.csv.systems_ips`.
Therefore the corresponding files are named `dfirtrack_main.importer.file.csv.systems_ips__valid` and `dfirtrack_main.importer.file.csv.systems_ips__invalid`.
As the names suggest one file contains legit data for testing.
The other file is intended to show file format evaluating capabilities of DFIRTrack.
Note that because of _Q Cluster_ there are no messages for wrong lines at the moment.
You can see the results of format checks within the log file of DFIRTrack.

You can find the importer in the systems list page at the button "Import CSV with IPs".
The file is expected to be a CSV with system name in first column and IP address in second column.
Choose the mentioned file (you have to place it within your local file system before).
Edit the rest of the data as it is needed.
After hitting "Save" button the systems will be created.
You certainly have to refresh the browser until the task is finished because it is asynchronously executed by _Q Cluster_.

## Clear database

To reuse an instance of DFIRTrack you don't have to reinstall everything.
The only dump of data (excepting meta data like log files) is the PostgreSQL database.
So after deleting the old and creating a new database you should be fine.

* login to database management system using `psql`: `$ sudo -u postgresql psql`
* delete already existing database: `psql> # DROP DATABASE dfirtrack;`
    * note that no programs (e. g. service, development server) are allowed to touch the database at that time
* create a fresh database: `psql> # CREATE DATABASE dfirtrack;`
* leave database management: `psql> # \q`
* change to virtual environment (if not done yet): `$ source ~/dfirtrack_venv/bin/activate`
* switch to directory: `(dfirtrack_venv) $ cd ~/dfirtrack`
* migrate database content: `(dfirtrack_venv) $ python3 manage.py migrate`
* create admin user and follow the provided instructions: `(dfirtrack_venv) $ python3 manage.py createsuperuser`
* start development server or service
