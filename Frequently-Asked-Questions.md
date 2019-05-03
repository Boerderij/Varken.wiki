**If you can't find a solution here, please ask on [Discord](https://discordapp.com/invite/AGTG44H). Don't post questions on the GitHub issues tracker.**

## General

* [Where can I find the official Grafana dashboard?](#general-q2)
* [How do I enable debug logging?](#general-q3)
* [Can I monitor multiple servers of X module?](#general-q4)
* [Can Varken import history from before it was installed?](#general-q5)
* [Varken is complaining about an invalid fallback IP for tautulli](#general-q6)
* [I get these weird python errors like `SyntaxError: invalid syntax` when I try and start Varken!?!](#general-q7)
* [I get `influxdb.exceptions.InfluxDBClientError: invalid name` when trying to run Varken!](#general-q8)

## Grafana

* [I imported the dashboard and it's all blank!](#grafana-q1)
* [Are 3rd party dashboards supported?](#grafana-q2)
* [Grafana with docker-compose will not start! It says "You may have issues with file permissions"!](#grafana-q3)
* [What should my Influx datasource be configured to in Grafana?](#grafana-q4)

## UniFi

* [I get a KeyError when enabling UniFi!](#unifi-q1)

## Influxdb

* [How can I query influx to make sure there is data?](#influx-q1)

### General

#### <a id="general-q2">Q:</a> Where can I find the official Grafana dashboard?
**A:** You can find them on the [Grafana Site](https://grafana.com/dashboards?category=databases&search=varken%20%5Bofficial%5D).

Note: Grafana is used in our examples but not required, nor packaged as part of Varken. Panel examples now exist in both nightly and tagged releases hosted on grafana.com (link above). 

#### <a id="general-q3">Q:</a> How do I enable debug logging?
**A:** You can enable debug by adding `--debug` to the command line when starting Varken. For docker images, use the environment variable `-e DEBUG=True`.

#### <a id="general-q4">Q:</a> Can I monitor multiple servers of X module?
**A:** You sure can! Please see [Configuration](https://github.com/Boerderij/Varken/wiki/Configuration#how-do-i-configure-multiple-servers) for more information. 

#### <a id="general-q5">Q:</a> Can Varken import history from before it was installed?
**A:** No, Varken can only start logging history after it is installed and while it is running. 

#### <a id="general-q6">Q:</a> Varken is complaining about an invalid fallback IP for tautulli
**A:** You need to set `fallback_ip` to the public ip address of your plex server. This is easily found [here](https://ifconfig.co/). If you are worried about your dynamic public IP changing, please keep in mind that with the way ISPs assign your dynamic ip address leases, unless you were to turn your router off and have it off EXACTLY when your lease expires and for a while after that you will still obtain the same public IP. This is the nature of IP address leasing!

#### <a id="general-q7">Q:</a> I get these weird python errors like `SyntaxError: invalid syntax` when I try and start Varken!?!
**A:** Make sure you have the latest [Python 3.6.7+](https://www.python.org/downloads/release/python-367/) version of python installed. To check your python version use `python3 -V`

#### <a id="general-q8">Q:</a> I get `influxdb.exceptions.InfluxDBClientError: invalid name` when trying to run Varken!
**A:** If you created a user in influx for Varken to use it must be able to create the database `Varken`.

### Grafana

#### <a id="grafana-q1">Q:</a> I imported the dashboard and it's all blank!
**A:** You are missing one or both of the add on panels. Or Grafana is out of date. Verify you are running the latest 5.x.

[Pie Chart](https://grafana.com/plugins/grafana-piechart-panel/installation) - `grafana-cli plugins install grafana-piechart-panel`

[World Map](https://grafana.com/plugins/grafana-worldmap-panel/installation) - `grafana-cli plugins install grafana-worldmap-panel`

Restart Grafana after installing the panels. 

#### <a id="grafana-q4">Q:</a> What should my Influx datasource be configured to in Grafana?
**A:** Varken creates its own database called `varken`. You must configure your Influx datasource to point to that database. 

Example:

<img width="400" src="https://i.imgur.com/OLZs2ai.png">



#### <a id="grafana-q2">Q:</a> Are 3rd party dashboards supported?
**A:** We do not support troubleshooting 3rd party dashboards. We do provide [Official Example Dashboards](https://github.com/Boerderij/Varken/wiki/Installation#grafana). We recommend that you import this dashboard and use it as an example if you wish to create your own custom dashboard. 

#### <a id="grafana-q3">Q:</a> Grafana with docker-compose will not start! It says "You may have issues with file permissions"!
**A:** Run this command in the folder where you set your persistent storage for grafana. `curl -so grafana.ini https://bin.cajun.pro/raw/owuzeveruj`

### UniFi

#### <a id="unifi-q1">Q:</a> I get a KeyError when enabling UniFi!
**A:** If your KeyError is the name of your device, then you more than likely have your site named improperly. If you renamed the default site, your site is still named "Default" (note the capital D). If you have a secondary site, it is a randomly generated string you can find on your controller under $DATA_DIR/sites (e.g. 89sdrv8sd). If your KeyError is for "loadavg_1" then you need to update your controller to atleast 5.9.29 and then ensure your USG has the newest firmware (After the update).

### Influxdb

#### <a id="influx-q1">Q:</a> How can I query influx to make sure there is data?
**A:** You can either use the web browser version hosted by AWS with the [InfluxGUIBrowser](http://influxui.s3-website-us-east-1.amazonaws.com/#/settings), or you can run the queries inside your influx instance directly. 

An example query would be `SELECT "stream_count" FROM "Tautulli" WHERE ("type" = 'current_stream_stats') AND time >= now() - 65s`.