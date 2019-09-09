# DFIRTrack installation

## Distributions

DFIRTrack was successfully tested and installed on the following distributions / versions:

* Debian Stretch
* Ubuntu 16.04 LTS
* Ubuntu 18.04 LTS

## Test installation

### Preparation

* clone repository: `$ git clone https://github.com/stuhli/dfirtrack.git ~/dfirtrack`
* install `pip3`: `$ sudo apt install -y python3-pip`
* update `pip3`: `$ sudo pip3 install --upgrade pip`
* install `virtualenv`: `$ sudo apt install -y virtualenv`
* create virtual environment: `$ virtualenv -p /usr/bin/python3 ~/dfirtrack_venv`
* change to virtual environment: `$ source ~/dfirtrack_venv/bin/activate`
* install dependencies: `(dfirtrack_venv) $ pip3 install -r ~/dfirtrack/requirements.txt`

### Development server

* change to virtual environment (if not done yet): `$ source ~/dfirtrack_venv/bin/activate`
* change to DFIRTrack folder: `(dfirtrack_venv) $ cd ~/dfirtrack`
* create admin user and follow the provided instructions: `(dfirtrack_venv) $ python3 manage.py createsuperuser`
* start development server: `(dfirtrack_venv) $ python3 manage.py runserver` or `(dfirtrack_venv) $ python3 manage.py runserver 0:8000`
* browse to [localhost:8000](http://localhost:8000) or <IP>:8000 and log in

## Production installation

* use [Ansible for DFIRTrack](https://github.com/stuhli/dfirtrack_ansible) and follow the steps provided in its [README.md](https://github.com/stuhli/dfirtrack_ansible/blob/master/README.md)
* or use your own favorite setup
