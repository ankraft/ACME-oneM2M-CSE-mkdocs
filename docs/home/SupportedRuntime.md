# CSE Runtime Features

In addition to the oneM2M standard functionalities, 
the ACME CSE implements additional features to help with deployments and to
understand and learn about oneM2M.


## Database Bindings

The following database bindings are supported:

**PostgreSQL**

:	PostgreSQL is a powerful, open-source object-relational database system. 
	The ACME CSE can be configured to use a local or remote PostgreSQL database for data storage.


**TinyDB "file-based"**

:	[TinyDB](https://github.com/msiemens/tinydb){target=_new} is a fast and lightweight 
	document oriented database that is ideal for small installations.

	The database files are written atomically, so that an interrupted write does not damage them. If a database file cannot be written, e.g. because the disk is full, the changes are kept in memory and the write is retried periodically.  
	The database files can be backed up at startup and periodically, keeping a configurable number of backups. See [Database Settings](../setup/Configuration-database.md#general-settings) for more information.


**TinyDB "in-memory"**

:	[TinyDB](https://github.com/msiemens/tinydb){target=_new} can also be used as an in-memory database. 
	This is useful for testing and small installations.

	This database binding offers the fastest processing speed and response times.
	However, it offers no persistence of data between restarts.


## Additional CSE Runtime Features

The ACME CSE provides the following additional features:


**Guided Setup**

:	An interactive setup process that guides the user through the initial configuration of the CSE.


**HTTP Authorization**

:	Basic support for *basic* and *bearer* (token) authorization.


**HTTP Connection Pooling**

:	Connections for outgoing HTTP requests, e.g. notifications, are kept open and reused for the same peers. This reduces the overhead of repeatedly establishing connections.  
	See [HTTP Settings](../setup/Configuration-http.md#general-settings) for more information.


**HTTP CORS**

:	Support for *Cross-Origin Resource Sharing* to support http(s) redirects.

	*[CORS]: Cross-Origin Resource Sharing


**HTTP WSGI**

:	Support for the Python *Web Server Gateway Interface* to improve integration with a reverse proxy or API gateway, ie. Nginx.

	*[WSGI]: Web Server Gateway Interface


**Management Interface**

:	A management interface that provides several commands to manage the CSE and retrieve information about its operation. 
	The management interface is disabled by default and can be enabled in the configuration file.  
	See [CSE Management](../setup/Operation-management.md) for more information.


**Monitoring**

:	The CSE reports information about its own state, for example the free space of the storage it uses. This information is available in the console and through the management interface.  
	See [Monitoring](../setup/Operation-monitoring.md) for more information.


**Plugin System**

:	A plugin system to extend the functionalities of the CSE with custom plugins. 
	Plugins can be used to implement additional protocol bindings, management commands, and more.
	In addition, ACME's core plugins are only loaded when their functionalities are enabled, 
	which helps to keep the resource usage of the CSE low. It also increases portability,
	as plugins that use platform-specific dependencies are only loaded on platforms that support them.  

	See [Plugin Overview](../plugins/PluginsOverview.md) for more information about developing plugins for the ACME CSE.  

	Plugins that are contributed by the community are collected in the [ACME CSE Community Plugins repository](https://github.com/ankraft/ACME-oneM2M-CSE-plugins){target=_new}. See [Community-Contributed Plugins](../plugins/PluginCommunityContributed.md) for more information, including how to contribute your own plugins.

	A special type of plugins called *Interceptors* can be used to hook into the CSE's request processing and to, for example, modify requests and responses before they are processed by the CSE or sent to the client. See [Plugin Interceptors](../plugins/PluginInterceptors.md) for more information about Interceptors.

**Recording Requests**

:	Requests over Mca and Mcc to an from a CSE can be recorded. This may be used to inspect
	communication sequences between oneM2M entities and to debug requests.


**Remote Configuration**

:	Besides using a local configuration file, the ACME CSE can also use a [Apache Zookeeper](https://zookeeper.apache.org/){target=_new} server to [retrieve its configuration](../setup/Configuration-introduction.md#using-apache-zookeeper-for-configuration).  

	The configuration file can also be updated via the [management interface](../setup/Operation-management.md), with [automatic backups and fallback](../setup/Operation-management.md#configuration-backups-and-fallback) to the last working configuration.


**Script Interpreter**

:	The CSE includes a [Lisp-based script interpreter](../development/ACMEScript.md) to extent CSE functionalities, 
	implement simple AEs, prototypes, tests, and more.


**Testing: Upper Tester**

:	Basic support for the [Upper Tester](../setup/Operation-uppertester.md) protocol defined in oneM2M's [TS-0019](https://specifications.onem2m.org/ts-0019){target=_new},
	and additional command execution support.


**Text Console**

:	Control and manage the CSE, inspect resources, and run scripts in a text [console](../setup/Console.md).  
	The log output is also displayed in the text console.


**Text UI**

:	A [text-based user interface](../setup/TextUI.md) to inspect resources and requests, configurations, 
	stats, manage resources, display diagrams, and more.


**Web UI**

:	A [Web UI](../setup/WebUI.md) that displays the oneM2M resource tree and offers a basic REST UI.


## Runtime Environments

The ACME CSE runs at least on the following runtime environments:

- Generic Linux  
	Including [Raspberry Pi OS (32bit)](../howtos/RaspberryPi.md) on [Raspberry Pi](../howtos/RaspberryPi.md).
- macOS
- MS Windows
- Jupyter Notebooks  
	ACME CSE can be run headless inside a [Jupyter Notebook](../development/Embedding_ACME.md#jupyter-notebooks).
- Docker  
	ACME CSE can be run in a [Docker container](../howtos/Docker.md).
