## All configuration must be done in the `varken.ini` config file. Make sure to restart varken after any changes.

# Table of Contents

* [How do I configure multiple servers?](#how-do-i-configure-multiple-servers)
* [Common](#common)
* [Global](#global)
* [Influxdb](#influxdb)
* [Tautulli](#tautulli-server-id)
* [Sonarr](#sonarr-server-id)
* [Radarr](#radarr-server-id)
* [Ombi](#ombi-server-id)
* [Sickchill](#sickchill-server-id)
* [Unifi](#unifi-server-id)

# How do I configure multiple servers?
1. Multiple servers can be configured by defining more than one server ID in the global parameters.
    * Example `tautulli_server_ids = 1,2`
1. Define a new configuration section that matches the server ID that was just added
    * Example:
    ```
    [tautulli-2]
    url = tautulli2.domain.tld:8181
    fallback_ip = 1.1.1.1
    apikey = xxxxxxxxxxxxxxxx
    ssl = true
    verify_ssl = true
    get_activity = true
    get_activity_run_seconds = 30
    get_stats = true
    get_stats_run_seconds = 3600
    ```

# Configuration details

## Common
* `url = <hostname, ip, port, and/or baseurl>`
    * Examples `url = instance.domain.tld:8181` or `url = instance.domain.tld:8181/baseURL`
    * Note: For Influx, the port must be specified separately. 

* `api = <api key for each instance>`
    * Example `api = 3bdac5c83902675a1111e98a78b69a2222` 

* `ssl = true/false`
    * Example `ssl = true` 
	* If you are communicating with an application (Tautulli, Sonarr, Radarr, etc.) over the internet. It is **HIGHLY** recommended that you enable `ssl`. You can get free certs from [Lets's Encrypt](https://letsencrypt.org/)

* `verify_ssl = true/false`
    * Example `verify_ssl = true` 
	* If you are communicating with an application (Tautulli, Sonarr, Radarr, etc.) over the internet. It is **HIGHLY** recommended that you enable `verify_ssl`. You can get free certs from [Lets's Encrypt](https://letsencrypt.org/)

## `[global]`
* `sonarr_server_ids = <list of server ids>`
    * Examples `sonarr_server_ids = 1,2`, `sonarr_server_ids = 1`
    * To disable use `false` or `0`

* `radarr_server_ids = <list of server ids>`
    * Examples `radarr_server_ids = 1,2`, `radarr_server_ids = 1`
    * To disable use `false` or `0`

* `tautulli_server_ids = <list of server ids>`
    * Examples `tautulli_server_ids = 1,2`, `tautulli_server_ids = 1`
    * To disable use `false` or `0`

* `ombi_server_ids = <list of server ids>`
    * Examples `ombi_server_ids = 1,2`, `ombi_server_ids = 1`
    * To disable use `false` or `0`

* `sickchill_server_ids = <list of server ids>` 
    * Examples `sickchill_server_ids = 1,2`, `sickchill_server_ids = 1`
    * To disable use `false` or `0`

## `[influxdb]`
* `port = <port for influx>`
    * Example `port = 8686` 

* `username = <username>`
    * Example `username = root` 

* `password = <password>`
    * Example `password = root` 


## `[tautulli-<server ID>]`
* `fallback_ip = <your wan IP>`
    * Example `fallback_ip = 1.2.3.4`
    * This is used when there is no public IP listed in Tautulli. This can happen when you are streaming locally. This is for location lookups only! **Set this to your public IP**. This is only for location lookups when there is a failure to determine a location. If your IP is dynamic this **does not have to be changed** every time. This is for a general location only. 

* `get_activity = <true/false>`
    * Example `get_activity = true`
	* Pulls stream information from Tautulli.

* `get_activity_run_seconds = <time in seconds>`
    * Example `get_activity_run_seconds = 30`
	* Interval in which `get_activity` is called. 

* `get_stats = <true/false>`
    * Example `get_stats = true`
	* Pulls library information from Tautulli.

* `get_stats_run_seconds = <time in seconds>`
    * Example `get_stats_run_seconds = 3600`
	* Interval in which `get_stats` is called. 

## `[sonarr-<server ID>]`
* `missing_days = <number of days>`
    * Example `missing_days = 7`
	* Pulls missing episodes in the last X days from Sonarr.
	* Note: No data will be displayed unless there are missing shows within the defined interval. Check Sonarr's calendar to verify what should be displayed. 

* `missing_days_run_seconds = <time in seconds>`
    * Example `get_stats_run_seconds = 300`
	* Interval in which `missing_days` is called. 

* `future_days = <number of days>`
    * Example `future_days = 1`, `1` includes today. `2` would be today and tomorrow.
	* To disable set to `0`
	* Pulls episodes that are slated for X days as well as their download state.

* `future_days_run_seconds = <time in seconds>`
    * Example `future_days_run_seconds = 300`
	* Interval in which `future_days` is called. 

* `queue = <true/false>`
    * Example `queue = true`
	* Pulls queue information from Sonarr.

* `queue_run_seconds = <time in seconds>`
    * Example `queue_run_seconds = 300`
	* Interval in which `queue` is called. 

## `[radarr-<server ID>]`
* `queue = <true/false>`
    * Example `get_stats = true`
	* Pulls queue information from Radarr.

* `queue_run_seconds = <time in seconds>`
    * Example `queue_run_seconds = 300`
	* Interval in which `queue` is called. 

* `get_missing = <true/false>`
    * Example `get_missing = true`
	* Pulls missing movies from Radarr.

* `get_missing_run_seconds = <time in seconds>`
    * Example `get_missing_run_seconds = 300`
	* Interval in which `get_missing` is called. 

## `[ombi-<server ID>]`
* `get_request_type_counts = <true/false>`
    * Example `get_request_type_counts = true`
	* Pulls all requests, type of request, and status from Ombi. 

* `request_type_run_seconds = <time in seconds>`
    * Example `request_type_run_seconds = 300`
	* Interval in which `get_request_type_counts` is called. 

* `get_request_total_counts = <true/false>`
    * Example `get_request_total_counts = true`
	* Pulls request totals from Ombi. 

* `request_total_run_seconds = <time in seconds>`
    * Example `request_total_run_seconds = 300`
	* Interval in which `get_request_total_counts` is called. 

* `get_issue_status_counts = <true/false>`
    * Example `get_issue_status_counts = true`
	* Pulls issue totals from Ombi. 

* `issue_status_run_seconds = <time in seconds>`
    * Example `issue_status_run_seconds = 300`
	* Interval in which `get_issue_status_counts` is called. 

## `[sickchill-<server ID>]`
* `get_missing = <true/false>`
    * Example `get_missing = true`
	* Pulls missing episodes from sickchill.

* `get_missing_run_seconds = <time in seconds>`
    * Example `get_missing_run_seconds = 300`
	* Interval in which `get_missing` is called. 

## `[unifi-<server ID>]`
* `username = <username>`
    * Example `username = ubnt` 

* `password = <password>`
    * Example `password = ubnt` 

* `site = <site name>`
    * Example `site = Default` 

* `usg_name = <usg name>`
    * Example `usg_name = MyRouter` 

* `get_usg_stats_run_seconds = <time in seconds>`
    * Example `get_usg_stats_run_seconds = 300`
	* Interval in which `usg_stats` is called. 
