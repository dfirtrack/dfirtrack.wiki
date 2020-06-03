# Playing around with example data

To test some features of DFIRTrack to import data (named "Importers" or "Creators"), some files containing example data are delivered.
These files should help you to understand, how some features work.
They should also show you, how formats of files are expected to be (note that there is no complete testing implemented so far for proper format or content in every case).
They are essentially named after the corresponding python modules to make them easier to find if you want to adapt them.
You can find them in the folder `example_data`.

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
* close the open database connections by stopping the "dfirtrack\_app\_1" docker container: `$ docker stop dfirtrack_app_1`
* copy the example case databse sql file to the docker container: `$ docker cp example_data/dfirtrack_example.sql dfirtrack_db_1:/dfirtrack_example.sql`
* run a bash prompt inside the docker container of the psql database: `$ docker exec -it dfirtrack_db_1 /bin/bash`
* delete already existing database (if necessary, e. g. because of Ansible): `root: $ dropdb -U dfirtrack dfirtrack`
* create clean database: `root: $ creatdb -U dfirtrack dfirtrack`
* import example database `root: $ psql -U dfirtrack dfirtrack < example_data/dfirtrack_example.sql`
* exit the bash prompt in docker container `dfirtrack_db_1`: `root: $ exit`
* start the "dfirtrack\_app\_1" docker container: `$ docker start dfirtrack_app_1`
* login to DFIRTrack (web interface) using username "forensics" and password "foobar123!"

## Clear database

To reuse an instance of DFIRTrack after testing you don't have to reinstall everything.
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
