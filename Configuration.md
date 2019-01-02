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
* `url = <hostname, ip, and/or port>`
    * Example `url = instance.domain.tld:8181` 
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

* `ciscoasa_server_ids = <list of server ids>`
    * Examples `ciscoasa_server_ids = 1,2`, `ciscoasa_server_ids = 1`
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
    * This is used when there is no public IP listed in Tautulli. This can happen when you are streaming locally. This is for location lookups only! **Set this to your public IP**. You do not need to change this value if your IP changes. This is only for location lookups when there is a failure to determine a location. If your IP is dynamic this **does not have to be changed** every time. This is for a general location only. 

get_activity = true
get_activity_run_seconds = 30
get_stats = true
get_stats_run_seconds = 3600

## `[sonarr-<server ID>]`
missing_days = 7
missing_days_run_seconds = 300
future_days = 1
future_days_run_seconds = 300
queue = true
queue_run_seconds = 300

## `[radarr-<server ID>]`
queue = true
queue_run_seconds = 300
get_missing = true
get_missing_run_seconds = 300

## `[ombi-<server ID>]`
url = ombi.domain.tld
apikey = xxxxxxxxxxxxxxxx
ssl = false
verify_ssl = false
get_request_type_counts = true
request_type_run_seconds = 300
get_request_total_counts = true
request_total_run_seconds = 300
get_issue_status_counts = true
issue_status_run_seconds = 300

## `[sickchill-<server ID>]`
get_missing = true
get_missing_run_seconds = 300

## `[ciscoasa-<server ID>]`
username = cisco
password = cisco
outside_interface = WAN
get_bandwidth_run_seconds = 300
