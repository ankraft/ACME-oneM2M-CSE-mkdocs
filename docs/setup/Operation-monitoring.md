# Monitoring

The CSE reports information about its own state, for example the free space of the storage it uses. This information is part of the CSE's status, which is available in the [console](../setup/Console.md) and through the [CSE Management API](../setup/Operation-management.md).


## Storage

The CSE measures the free space of the volumes that hold its directories. Only the directories that the current configuration uses are measured:

| Directory  | Description                                                                                       | Measured when                                                                                                                  |
|------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| *database* | The directory of the database files ([\[database.tinydb\]:path](../setup/Configuration-database.md#tinydb)).        | the TinyDB database is used                                                                                                    |
| *backup*   | The directory of the database backups ([\[database\]:backupPath](../setup/Configuration-database.md#general-settings)). | the TinyDB database is used and backups are enabled ([\[database\]:backupCount](../setup/Configuration-database.md#general-settings) > 0) |
| *log*      | The directory of the log files ([\[logging\]:path](../setup/Configuration-logging.md#general-settings)).             | file logging is enabled ([\[logging\]:enableFileLogging](../setup/Configuration-logging.md#general-settings))                    |
| *runtime*  | The CSE's [base directory](../setup/Running.md#different-base-directory).                                           | always                                                                                                                         |

Directories on the same volume are combined into one entry, so that each volume is listed and measured only once. A directory that doesn't exist yet is measured at its nearest existing parent directory.

The free space is measured each time the status is requested; it is not cached. The values are in bytes, but the file system reports them in whole blocks (usually 4 KiB), and they only change when data is actually written to the disk.

!!! note "PostgreSQL"
	The storage of a PostgreSQL database is not measured, because it is managed by the database server, which may run on a different host.


### Showing the Storage Information

**Console**  
The *Free Storage* panel of the statistics view (key `s`, or `CTRL-S` to refresh it continuously) shows the free space of each directory's volume, in percent and as a size.

**CSE Management API**  
The status returned by the [CSE Management API](../setup/Operation-management.md#cse-status) contains the storage information in the *runtime.storage* field. It is a list with one entry per volume:

```json title="Example: runtime.storage"
{
    "runtime": {
        "storage": [
            {
                "mountPoint": "/",
                "directories": {
                    "database": "/home/acme/runtime/data",
                    "backup": "/home/acme/runtime/data/backup",
                    "runtime": "/home/acme/runtime"
                },
                "total": 494384795648,
                "used": 312476540928,
                "free": 181908254720,
                "percentFree": 36.8
            },
            {
                "mountPoint": "/mnt/logs",
                "directories": {
                    "log": "/mnt/logs/acme"
                },
                "total": 107374182400,
                "used": 21474836480,
                "free": 85899345920,
                "percentFree": 80.0
            }
        ]
    }
}
```

| Field         | Description                                                                                              |
|---------------|----------------------------------------------------------------------------------------------------------|
| *mountPoint*  | The mount point of the volume, e.g. */* or *C:\\*.                                                       |
| *directories* | The CSE's directories on this volume (*database*, *backup*, *log*, *runtime*) and their absolute paths.  |
| *total*       | The size of the volume in bytes.                                                                         |
| *used*        | The used space in bytes.                                                                                 |
| *free*        | The free space in bytes that is available to the CSE.                                                    |
| *percentFree* | The free space in percent of the volume's size, rounded to one decimal place.                            |
| *error*       | Only present if the volume could not be measured: the reason. The entry then has no mount point or sizes. |

**Plugins**  
Plugins can get the same information directly with [ManagementSupport.getStorageUsage()](https://api.acmecse.net/acmecse.runtime.Management.ManagementSupport.html#getStorageUsage){target="_new"}.


### Warnings and Refusing Requests

The CSE itself only measures the free space. The following plugins from the [ACME CSE Community Plugins repository](https://github.com/ankraft/ACME-oneM2M-CSE-plugins){target=_new} add more functions, such as [monitoring storage levels](https://github.com/ankraft/ACME-oneM2M-CSE-plugins/tree/main/StorageMonitor){target=_new} and [controlling request admission based on available space](https://github.com/ankraft/ACME-oneM2M-CSE-plugins/tree/main/AdmissionControl){target=_new}.
