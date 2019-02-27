# Distributions

DFIRTrack was successfully installed on the following distributions / versions:

* Debian Stretch
* Ubuntu 16.04 LTS

# Installation

**Note: The following description is still incomplete (because of the lack of a generic `settings.py`.**

## Preparation

* clone repository: `$ git clone https://github.com/stuhli/dfirtrack.git ~/dfirtrack`
* install `pip3`: `$ sudo apt install -y python3-pip`
* update `pip3`: `$ sudo pip3 install --upgrade pip`
* install `virtualenv`: `$ sudo apt install -y virtualenv`
* create virtual environment: `$ virtualenv -p /usr/bin/python3 ~/dfirtrack_venv`
* change to virtual environment: `$ source ~/dfirtrack_venv/bin/activate`
* install dependencies: `(dfirtrack_venv) $ pip3 install -r ~/dfirtrack/requirements.txt`

## Development server

* change to virtual environment (if not already done): `$ source ~/dfirtrack_venv/bin/activate`
* change to DFIRTrack folder: `(dfirtrack_venv) $ cd ~/dfirtrack`
* start development server: `(dfirtrack_venv) $ python3 manage.py runserver 0:8000`
