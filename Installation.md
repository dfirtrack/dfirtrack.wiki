# DFIRTrack installation

## Distributions

DFIRTrack was successfully tested and installed on the following distributions / versions:

* Ubuntu 18.04 LTS
* Ubuntu 20.04 LTS

## Minimal installation

* clone repository: `$ git clone https://github.com/stuhli/dfirtrack.git ~/dfirtrack`
* create virtual environment: `$ virtualenv -p /usr/bin/python3 ~/dfirtrack/venv`
* activate virtual environment: `$ source ~/dfirtrack/venv/bin/activate`
* install dependencies: `(venv) $ pip3 install -r ~/dfirtrack/requirements.txt`
* change to DFIRTrack folder: `(venv) $ cd ~/dfirtrack`
* setup initial database data: `(venv) $ python3 manage.py migrate`
* create cache table: `(venv) $ python3 manage.py createcachetable`
* create admin user and follow the provided instructions: `(venv) $ python3 manage.py createsuperuser`
* start development server: `(venv) $ python3 manage.py runserver` or `(venv) $ python3 manage.py runserver 0:8000`
* browse to [localhost:8000](http://localhost:8000) or <IP>:8000 and log in

If you use this setup for testing and you do not create a `local_settings.py` file, turn on debug mode in `dfirtrack/settings.py` (otherwise you will encounter issues with the static files):

`DEBUG = True`

## Production installation

* use Ansible for DFIRTrack and follow the steps provided in its [Wiki](https://github.com/stuhli/dfirtrack/wiki/Ansible)
* or use your own favorite setup
