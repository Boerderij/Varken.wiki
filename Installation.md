### This guide assume you have [Python 3.6.7+](https://www.python.org/downloads/release/python-367/) installed already.

----

### Operating Systems:

* [Linux](#linux)
* [Docker](#docker)


## Linux

Varken will be installed to `/opt/Varken`.

* Open a terminal
* Install Git
  * Ubuntu/Debian: `sudo apt-get install git-core`
  * Fedora: `sudo yum install git`
* Install python3.6.7+ if needed on your system
* Type: `cd /opt`
* Type: `git clone https://github.com/Boerderij/Varken.git`
* Optional:
  * Ubuntu/Debian: `sudo addgroup varken && sudo adduser --system --no-create-home varken --ingroup varken`
  * CentOS/Fedora: `sudo adduser --system --no-create-home varken`
* Type: `cd Varken`
* Type: `/usr/bin/python3 -m venv /opt/Varken/varken-venv` to create the virtual environment for Varken
* Type: `/opt/Varken/varken-venv/bin/python -m pip install -r requirements.txt` to install requred python modules.
* Type: `cp /opt/Varken/data/varken.example.ini /opt/Varken/data/varken.ini` to create your initial config file
* Type: `nano /opt/Varken/data/varken.ini`. Make the appropriate changes to varken.ini
* Type: `sudo chown varken:varken -R /opt/Varken` if you created a user for running Varken.
* Type: `/opt/Varken/varken-venv/bin/python /opt/Varken/Varken.py
` to start Varken
* To run Varken in the background on startup, refer to [Install as a daemon systemd example](https://github.com/Boerderij/Varken/blob/master/varken.systemd)

## Docker
Example:
```
docker run -d \
  --name=varken \
  -v <path to data>:/config \
  -e PGID=<gid> -e PUID=<uid> \
  -e TZ=America/Chicago \
  boerderij/varken
```

#### Tags
* **latest**
* **nightly**
* **release-tag** e.g. v1.0

#### Upgrading with docker
```sh
docker stop varken
docker rm varken
# Run deploy command above
```
