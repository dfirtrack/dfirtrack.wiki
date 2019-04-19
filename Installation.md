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

### Get `settings.py`

**Note: There is no`settings.py` in the repo at the moment. Follow these steps to get one.**

* you can get `settings.py` from the corresponding [DFIRTrack Ansible repo](https://github.com/stuhli/dfirtrack_ansible/blob/master/roles/dfirtrack/templates/settings.py.j2)
* choose either the version of `master` or `develop` branch (corresponding to the branch of DFIRTrack)
* rename `settings.py.j2` to `settings.py` and place it in `~/dfirtrack/dfirtrack/settings.py`

* change the database part from PostgreSQL (*production*) ...

```python
# Database

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': '{{ postgresql_database }}',
        'USER': '{{ postgresql_user }}',
        'PASSWORD': '{{ postgresql_user_password }}',
        'HOST': 'localhost',
        'PORT': '',
    }
}

```

... to SQLite (*development*)

```python
# Database

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

### Development server

* change to virtual environment (if not done yet): `$ source ~/dfirtrack_venv/bin/activate`
* change to DFIRTrack folder: `(dfirtrack_venv) $ cd ~/dfirtrack`
* start development server: `(dfirtrack_venv) $ python3 manage.py runserver 0:8000`

## Production installation

* use [Ansible for DFIRTrack](https://github.com/stuhli/dfirtrack_ansible) and follow the steps provided in its [README.md](https://github.com/stuhli/dfirtrack_ansible/blob/master/README.md)
