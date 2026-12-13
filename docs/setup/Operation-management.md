# Operation - CSE Management API

If enabled, the CSE provides a management API that allows to retrieve configuration and status information, stream logs and requests
as well as to reset, shutdown and restart the CSE. This API is intended for operational tasks and monitoring of the CSE.

Management commands can be sent to the CSE via HTTP requests.


## Enabling CSE Management

The CSE management API is disabled by default. To enable it, set the [*enableManagementEndpoint*](../setup/Configuration-http.md#general-settings) setting in the configuration file to `true`:

```ini title="Enable CSE Management"
[http]
enableManagementEndpoint=true
```

### Authentication

By default, authentication is **not** enabled for accessing the CSE management API. To enable authentication, you need to configure the appropriate credentials and authentication mechanisms in the CSE configuration file. This is done by adding the a username or token with the following setting to the `[http.security]` section:

```ini title="Enable Authentication for CSE Management API"
[http.security]
managementEndpointUser=username-or-token
```

In addition you must also add a corresponding entry for the username/password to the [http authentication file](../setup/Certificates.md#http-authentication) or a token to the [http token file](../setup/Certificates.md#bearer-token-authentication).

Also, the appropriate authentication method must be enabled for the HTTP binding in order for the management API authentication to take effect.

```ini title="Enable Authentication for HTTP Binding"
[http.security]
enableBasicAuth=true
enableTokenAuth=true
```

The following example shows how to use the management API with basic authentication enabled.

```bash title="Using Management API with Basic Authentication"
curl -u <username>:<password> http://localhost:8080/__mgmt__/
```

## Management Commands

The CSE management interface provides several commands that can be used to manage the CSE and retrieve information about its operation. The commands are sent as HTTP requests to the management endpoint, which is  located at `/__mgmt__` of the CSE's HTTP server.

GET requests only retrieve information. All commands that change the CSE's state, such as setting the log level or restarting the CSE, must be sent as POST, PUT or DELETE requests.

=== "GET Operations"

	| Command                                                                                                               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
	|:----------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
	| help                                                                                                                  | Show a list of available management commands.                                                                                                                                                                                                                                                                                                                                                                                                                                   |
	| creds/httpbasic<br>creds/httptoken<br>creds/wsbasic<br>creds/wstoken                                                  | Get the credentials for HTTP and WebSocket authentication.                                                                                                                                                                                                                                                                                                                                                                                                                      |
	| config/config<br>config/backups<br>config/file<br>config/path<br>config/retrieve/&lt;n>                               | Configuration management.<br>`config/config` returns the current configuration of the CSE in JSON format.<br/>`config/backups` returns information about the [configuration file backups](#configuration-backups-and-fallback) in JSON format.<br/>`config/file` returns the raw contents of the CSE's configuration file.<br/>`config/path` returns the file system path of that configuration file, and reports if a [backup is in use](#configuration-backups-and-fallback).<br/>`config/retrieve/<n>` returns the raw contents of the [configuration file backup](#configuration-backups-and-fallback) *n* (1 is the newest). |
	| log                                                                                                                   | Stream the live log output of the CSE. The log will continue to stream until the connection is closed.                                                                                                                                                                                                                                                                                                                                                                          |
	| loglevel                                                                                                              | Get the log level of the CSE.                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
	| policies/attributes\[/&lt;filter>]<br>policies/flexcontainers\[/&lt;filter>]<br>policies/resourcetypes\[/&lt;filter>] | Get the current policies of the CSE in JSON format. This includes the attribute policies, flexcontainer policies, and resource type policies.<br>A simple filter can be applied to each policy type. Only items containing the filter string will be returned.                                                                                                                                                                                                                  |
	| registrations                                                                                                         | Get the current registrations of the CSE in JSON format. This includes the registrations to remote CSEs, service providers and the registrations of local AEs.                                                                                                                                                                                                                                                                                                                  |
	| requests<br>requests/status<br>requests/puml                                                                          | Stream a live output of the current requests of the CSE in JSON format, get the status of request recording, and get a UML sequence diagram of the recorded requests.                                                                                                                                                                                                                                                                                                           |
	| status<br>status/interceptors<br>status/modules<br>status/plugins<br>status/services                                  | Get the current status of the CSE in JSON format. This includes information about the CSE resources, operational parameters, modules, plugins, interceptors, and services.                                                                                                                                                                                                                                                                                                      |

=== "POST Operations"

	| Command                                                              | Description                                                                                                                       |
	|:---------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------|
	| help                                                                 | Show a list of available POST management commands.                                                                                |
	| config/file<br>config/restore/&lt;n>                                 | Upload a new configuration file, replacing the CSE's current one. The raw file content is sent as the request body.<br>`config/restore/<n>` restores the [configuration file backup](#configuration-backups-and-fallback) *n* (1 is the newest) in the same way.<br>The CSE must be [restarted](#restart-the-cse) for the new configuration to take effect. |
	| creds/httpbasic<br>creds/httptoken<br>creds/wsbasic<br>creds/wstoken | Adding credentials for HTTP and WebSocket authentication.<br>These commands expect a JSON payload with the necessary credentials. |
	| creds/reload                                                         | Reload the credentials for HTTP and WebSocket authentication.                                                                     |
	| loglevel/&lt;level>                                                  | Set the log level of the CSE. The log level can be set to `info`, `debug`, `warning`, `error`, or `off`.                         |
	| registrations/refresh                                                | Initiate a manual registration refresh.                                                                                           |
	| requests/enable<br>requests/disable                                  | Enable or disable request recording.                                                                                              |
	| reset                                                                | Reset the CSE to its initial state. This will clear all resources from the CSE.                                                   |
	| restart                                                              | Shutdown the CSE to restart it. The CSE will **not** restart internally, but it will exit with an exit code 82. See also the example below. |
	| shutdown                                                             | Shutdown the CSE normally. The CSE will exit with an exit code 0.                                                                 |

=== "PUT Operations"

	| Command                                                              | Description                                                                                                                         |
	|:---------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------|
	| creds/httpbasic<br>creds/httptoken<br>creds/wsbasic<br>creds/wstoken | Updating credentials for HTTP and WebSocket authentication.<br>These commands expect a JSON payload with the necessary credentials. |

=== "DELETE Operations"

	| Command                                                                                                                | Description                                                 |
	|:-----------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------|
	| creds/httpbasic/&lt;username><br>creds/httptoken/&lt;token><br>creds/wsbasic/&lt;username><br>creds/wstoken/&lt;token> | Deleting credentials for HTTP and WebSocket authentication. |

All commands with subcommands (e.g., `status` and `requests`) also have a *help* subcommand that provides more detailed information about the available subcommands and their usage. For example, to get more information about the `status` command, you can send the following request:

```bash title="Get help for status command"
curl -X GET http://localhost:8080/__mgmt__/status/help
```

## Examples

The following examples show how to send requests to the management API using [curl](https://curl.se){target="_blank"}.

### CSE Configuration

```bash title="CSE Configuration"
# Get the CSE's current configuration (JSON)
curl -X GET http://localhost:8080/__mgmt__/config/config

# Get the raw contents of the CSE's configuration file
curl -X GET http://localhost:8080/__mgmt__/config/file

# Get the file system path of the CSE's configuration file
curl -X GET http://localhost:8080/__mgmt__/config/path

# Upload a new configuration file, replacing the current one
curl -X POST http://localhost:8080/__mgmt__/config/file --data-binary @new_acme.ini
```

!!! Note
	Uploading a new configuration file does not take effect immediately. The CSE must be [restarted](#restart-the-cse) to apply the new configuration.

	Use `--data-binary` (not `-d`/`--data`) with *curl* when uploading a file so that newlines in the configuration file are preserved as-is.

#### Configuration Backups and Fallback

When a configuration file is uploaded, the CSE keeps the previous configuration file as a backup. If the uploaded file then fails to load when the CSE restarts, the CSE falls back to the newest backup that loads successfully. Without this, a broken upload would prevent the CSE from starting, and the management API would no longer be available to fix it.

- **Location**: Backups are stored in the *configbackup* directory of the CSE's runtime directory, in a separate subdirectory for each configuration file (e.g. *configbackup/acme.ini/*). This way, several CSE instances can share the same runtime directory with different configuration files.
- **Number of backups**: The number of backups to keep is set by the [*configBackupCount*](../setup/Configuration-cse.md#startup) setting in the `[cse.operation.startup]` section. A value of `0` disables backups and the fallback. On the next upload, older backups beyond the configured number are removed. With a value of `0`, the configuration file's backup directory (including any broken files) is removed instead.
- **Manual edits**: The fallback only applies to a configuration file that was uploaded via the management API. If the configuration file was edited manually after the upload, the CSE does **not** fall back to a backup but fails to start as usual.
- **Detecting a fallback**: The CSE prints an error message on the console and writes a warning to the log. The broken configuration file is kept as *broken-&lt;timestamp>.ini* in the backup directory for inspection. While the CSE is running from a backup, `config/path` also reports which backup is used and where the broken file was saved:

```bash title="Check whether a backup is in use"
curl -X GET http://localhost:8080/__mgmt__/config/path
```

The `config/backups` command returns more detailed information about the backups of the current configuration file:

```bash title="Get information about the configuration backups"
curl -X GET http://localhost:8080/__mgmt__/config/backups
```

```json title="Example response"
{
    "directory": "/home/acme/runtime/configbackup/acme.ini",
    "backupCount": 5,
    "lastUploadTime": "2026-12-08T10:15:00.123456+00:00",
    "fallbackActive": false,
    "fallbackInfo": null,
    "backups": [
        { "name": "config-1.ini", "size": 4211, "modified": "2026-12-08T10:15:00.120000+00:00" },
        { "name": "config-2.ini", "size": 4198, "modified": "2026-12-01T09:02:11.540000+00:00" }
    ],
    "broken": []
}
```

| Field          | Description                                                                                         |
|:---------------|:----------------------------------------------------------------------------------------------------|
| directory      | The backup directory of the current configuration file.                                             |
| backupCount    | The configured number of backups to keep (*configBackupCount*).                                     |
| lastUploadTime | The time of the last configuration file upload, or *null* if no file was uploaded yet.              |
| fallbackActive | *true* if the uploaded configuration file failed to load and the CSE is running from a backup.     |
| fallbackInfo   | Which backup is used and where the broken file was saved, or *null* if no fallback happened.       |
| backups        | The backup files, newest first (*config-1.ini* is the newest).                                      |
| broken         | Uploaded configuration files that failed to load, kept for inspection.                              |

A backup can be retrieved and restored by its number, where *1* is the newest backup. Restoring a backup works like uploading its content: the current configuration file becomes the newest backup, so a restore can be undone, and the fallback still applies if the restored file fails to load. The CSE must be [restarted](#restart-the-cse) for the restored configuration to take effect.

```bash title="Retrieve and restore a configuration backup"
# Get the raw contents of the backup 2
curl -X GET http://localhost:8080/__mgmt__/config/retrieve/2

# Restore the backup 2 as the current configuration file
curl -X POST http://localhost:8080/__mgmt__/config/restore/2
```

!!! Note
	Because a restore (and an upload) renumbers the backups, the backup numbers change after each restore. Use `config/backups` to check the current numbers before restoring again.


### CSE Log Streaming

```bash title="Stream CSE Logs"
curl -X GET http://localhost:8080/__mgmt__/log
```
This will stream the live log output of the CSE.  The log will continue to stream until the connection is closed, e.g. by pressing `Ctrl+C` in the terminal.


### CSE Logging

```bash title="CSE Logging"
# Get the CSE's Log Level
curl -X GET http://localhost:8080/__mgmt__/loglevel

# Set the CSE's Log Level, e.g. to debug
curl -X POST http://localhost:8080/__mgmt__/loglevel/debug

# Disable CSE Log Output
curl -X POST http://localhost:8080/__mgmt__/loglevel/off
```


### Shutdown the CSE

```bash title="Shutdown CSE"
curl -X POST http://localhost:8080/__mgmt__/shutdown
```


### Restart the CSE

```bash title="Restart CSE"
curl -X POST http://localhost:8080/__mgmt__/restart
```
This will shutdown the CSE and exit with an exit code 82. 

The CSE will **not** restart automatically. To support this one needs
to check the exit code of the CSE and restart it manually or via a script.

The following example code shows how to restart the CSE automatically using a shell script:

=== "Bash Shell"
	```bash title="Restart CSE with Bash Shell"
	while true; do
		python -m acmecse
		if [ $? -ne 82 ]; then
			break
		fi
		echo "Restarting ACME CSE..."
	done
	```

=== "Fish Shell"
	```fish title="Restart CSE with Fish Shell"
	while true
		python -m acmecse
		if test $status -ne 82
			break
		end
		echo "Restarting ACME CSE..."
    end
	```

### Stream CSE Requests

```bash title="Stream CSE Requests"
# Stream CSE Requests
curl -X GET http://localhost:8080/__mgmt__/requests
```

### Request Recording

```bash title="Request Recording"

# Enable Request Recording
curl -X POST http://localhost:8080/__mgmt__/requests/enable

# Disable Request Recording
curl -X POST http://localhost:8080/__mgmt__/requests/disable

# Get Request Recording Status
curl -X GET http://localhost:8080/__mgmt__/requests/status
```

### CSE Registrations

```bash title="CSE Registrations"
# Get CSE Registrations
curl -X GET http://localhost:8080/__mgmt__/registrations

# Refresh CSE Registrations
curl -X POST http://localhost:8080/__mgmt__/registrations/refresh
```

### CSE Status

```bash title="CSE Status"
# Get CSE Status
curl -X GET http://localhost:8080/__mgmt__/status

# Get Loaded Python Modules
curl -X GET http://localhost:8080/__mgmt__/status/modules

# Get Loaded Plugins, their Status and Dependencies
curl -X GET http://localhost:8080/__mgmt__/status/plugins

# Get Registered Services
curl -X GET http://localhost:8080/__mgmt__/status/services
```

The CSE status also contains information about the free space of the storage the CSE uses. See [Monitoring](../setup/Operation-monitoring.md#storage) for details.

### Managing Credentials

```bash title="Managing Credentials"

# Add a new HTTP Basic credential
curl -X POST http://localhost:8080/__mgmt__/creds/httpbasic -d '{"username": "user1", "password": "pass1"}'

# Update an existing HTTP Basic credential
curl -X PUT http://localhost:8080/__mgmt__/creds/httpbasic -d '{"username": "user1", "password": "newpass1"}'

# Delete an existing HTTP Basic credential
curl -X DELETE http://localhost:8080/__mgmt__/creds/httpbasic/user1

# Add a new WebSocket Token credential
curl -X POST http://localhost:8080/__mgmt__/creds/wstoken -d '{"token": "token1"}'

# Update an existing WebSocket Token credential
curl -X PUT http://localhost:8080/__mgmt__/creds/wstoken -d '{"token": "token1", "new": "newtoken1"}'

# Delete an existing WebSocket Token credential
curl -X DELETE http://localhost:8080/__mgmt__/creds/wstoken/token1

# Reload the HTTP and WebSocket credentials
curl -X POST http://localhost:8080/__mgmt__/creds/reload

```
