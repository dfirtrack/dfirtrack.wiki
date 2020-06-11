# Ansible

## About

The [Ansible](https://docs.ansible.com/ansible/latest/index.html) playbook and role (`ansible`) were made for installing DFIRTrack on a Linux server.
The following distributions are currently tested:

* Debian Stretch
* Ubuntu 16.04 LTS
* Ubuntu 18.04 LTS

Beside the installation of DFIRTrack several tasks are executed alongside.
It is planned to build another role that only takes the minimum needed steps for successful plain installation.

## Usage

### Pre-execution steps

#### Ansible host preparation

You need Ansible installed on your local or remote Ansible host.

#### Debian Stretch preparation

Install `sudo` (`# apt install -y sudo`) and add your favorite deployment user to `sudo` group (`# usermod -aG sudo <USER>`).

**Attention:**

The used default deployment user is called "forensics".
If you wish to change, edit the variable `ansible_ssh_user` in `ansible/group_vars/all`.

#### Ubuntu 16.04 LTS / 18.04 LTS preparation

Install `python` (e. g. `$ sudo apt install -y python`).

#### Fast testing

For fast testing the playbook may be executed with the default values.
It was created with every option predefined.
So for first testing you may skip this section.

**Attention:**

The used default deployment user is called "forensics".
If you wish to change, edit the variable `ansible_ssh_user` in `ansible/group_vars/all`.

#### Production usage

For production usage (not publicly available!!!) it is recommended to think about the following values before executing:

* django secret key (there are many instructions in the wild how to generate it properly),
* path for the project (`<PROJECT_DIR>`),
* path for logging,
* path and project name (needed separately) for markdown documentation,
* dedicated user for PostgreSQL database,
* password for PostgreSQL database (default and dedicated user),
* path for database backup,
* URL for reaching the web interface (`<FQDN>`),
* service name for nginx logging,
* path for ngingx static webserver files,
* organization name and unit for self signed SSL certificates.

### Execution of Ansible playbook

* change to `ansible` directory of DFIRTrack repo,
* add destination host to `hosts` file like it is addressed by your ssh config,
* execute ansible: `ansible-playbook -i hosts [-k] -K dfirtrack.yml`,
* confirm or change the default values while executing.

### Post-execution steps

* login to destination host,
* source the virtual environment: `source <PROJECT_DIR>/venv/bin/activate`,
* change to project folder: `cd <PROJECT_DIR>`,
* create superuser: `python3 manage.py createsuperuser`,
* login to web interface (`https://<FQDN>`),
* additional administration is possible due to admin UI (`https://<FQDN>/admin`).

## Background information

### Tasks

The following tasks are executed:

* clone [DFIRTrack repository](https://github.com/stuhli/dfirtrack) to a desired destination on destination host,
* install and prepare `django` project,
* copy and customize main project configuration file `settings.py`,
* prepare folders for logging and markdown documentation (in `mkdocs` style),
* configure `PostgreSQL` database (including users and passwords),
* prepare cronjob for database backup,
* install and configure `nginx` reverse proxy server including self signed SSL certificates,
* install WSGI server `gunicorn` as service,
* install `django-q` task queue as service,
* configure firewall `ufw`,
* prepare API call for `GIRAF` (project is not public yet),
* the dependencies are installed as described below and a virtual environment is established.

### Dependencies

The following dependencies and additional requirements will be installed and configured (partly in a virtual environment).
These are also needed for minimal installation:

* `django`,
* `django_q`,
* `djangorestframework`,
* `git`,
* `gunicorn`,
* `mkdocs`,
* `nginx`,
* `postgresql`,
* `psycopg2-binary`,
* `python-psycopg2`
* `python-psycopg2`,
* `python-setuptools`,
* `python3-pip`,
* `python3-virtualenv`,
* `PyYAML`,
* `requests`,
* `ufw`,
* `xlwt`.
