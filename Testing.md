# Testing

To test DFIRTrack you have the following possibilities:

* using Django's test-execution framework
* test the code coverage using `coverage`

## Prerequisites

Make sure to install the requirements:

```
$ git clone https://github.com/stuhli/dfirtrack.git ~/dfirtrack
$ virtualenv -p /usr/bin/python3 ~/dfirtrack/venv
$ source ~/dfirtrack/venv/bin/activate
$ pip3 install -r ~/dfirtrack/requirements.txt
(venv) $ cd ~/dfirtrack
```

## Testing with Django

Start the tests and wait for the results:

`(venv) $ python3 manage.py test --settings=dfirtrack.test_settings`

## Testing with coverage

Start the tests and monitor the results:

`(venv) $ coverage run manage.py test --settings=dfirtrack.test_settings`

Check the code coverage:

`(venv) $ coverage report -m`
