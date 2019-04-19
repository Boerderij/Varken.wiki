### This guide assumes you have [Python 3.6.7+](https://www.python.org/downloads/release/python-367/) installed already.

----

### Install Types:

* [Linux](#linux)
* [Docker](#docker-command-line)
* [Docker Compose](#docker-compose)
* [Unraid](#unraid)

### Grafana:

[Official Example Dashboards](https://grafana.com/dashboards?category=databases&search=varken%20%5Bofficial%5D)

1. Use the link above, then click on your desired dashboard version
1. Click `Copy ID to Clipboard`
1. In Grafana, click your dashboards menu dropdown, and then click `Import dashboard`
1. Paste the ID into the `Grafana.com Dashboard` field and then click into empty space on the screen. (This should change the screen to show `Importing Dashboard from Grafana.com`
1. Select your Varken datasource name in the dropdown labeled `Varken`
1. Click Import!


## Linux

Varken will be installed to `/opt/Varken`.

1. Open a terminal
1. Install Git
   * Ubuntu/Debian: `sudo apt-get install git-core`
   * Fedora: `sudo yum install git`
1. Install python3.6.7+ if needed on your system
1. Type: `cd /opt`
1. Type: `git clone https://github.com/Boerderij/Varken.git`
1. **Optional**:
    * Ubuntu/Debian: `sudo addgroup varken && sudo adduser --system --no-create-home varken --ingroup varken`
    * CentOS/Fedora: `sudo adduser --system --no-create-home varken`
1. Type: `cd Varken`
1. Type: `/usr/bin/python3 -m venv /opt/Varken/varken-venv` to create the virtual environment for Varken
1. Type: `/opt/Varken/varken-venv/bin/python -m pip install -r requirements.txt` to install requred python modules.
1. Type: `cp /opt/Varken/data/varken.example.ini /opt/Varken/data/varken.ini` to create your initial config file
1. Type: `nano /opt/Varken/data/varken.ini`. Make the appropriate changes to varken.ini
1. Type: `sudo chown varken:varken -R /opt/Varken` if you created a user for running Varken.
1. Type: `/opt/Varken/varken-venv/bin/python /opt/Varken/Varken.py
` to start Varken
1. To run Varken in the background on startup, refer to [Install as a daemon systemd example](https://github.com/Boerderij/Varken/blob/master/varken.systemd)

## Unraid

1. Search for Varken and click on `Click Here To Get More Results From DockerHub` 
    * Note: If you can’t see that link you need to enable additional dockerHub search results in CA Settings.
1. Select boerderij/varken and add the PGID and PUID and mount the appdata folder to /config. 
1. Click `Add another Path, Port, Variable, Label, or Device`
1. Select `Variable`
1. Type `TZ` in the key field. 
1. Type the timezone in the value field ie. `America/Chicago`
1. Make the appropriate changes to the [[Configuration]] for your environment.


## Docker command-line
Example:
```
docker run -d \
  --name=varken \
  -v <path to data>:/config \
  -e PGID=<gid> -e PUID=<uid> \
  -e TZ=America/Chicago \
  boerderij/varken
```
Make the appropriate changes to the [[Configuration]] for your environment.


#### Tags
* **latest**
* **develop**
* **release-tag** e.g. v1.0

#### Upgrading with docker command-line
```sh
docker stop varken
docker rm varken
# Run deploy command above
```

## Docker Compose
1. Install [docker-compose](https://docs.docker.com/compose/install/#prerequisites)
1. Save the [docker-compose.yml](https://github.com/Boerderij/Varken/blob/master/docker-compose.yml) file.
1. Make edits to at-least the volume paths/PUID/PGID/user variables and optionally anything else you need changed for your environment.  
(I save all docker configs under `/opt/dockerconfigs`)  
e.g. `mkdir /opt/dockerconfigs && cd /opt/dockerconfigs && mkdir grafana varken influxdb`
1. Type `docker-compose up -d -f /path/to/docker-compose.yml` or if you are already in the folder just type `docker-compose up -d`
1. Check that everything is running with `docker ps`
1. Make the appropriate changes to the [[Configuration]] for your environment.
