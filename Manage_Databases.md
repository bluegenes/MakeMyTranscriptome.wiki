MMT will manage databases itself by default, installing only the databases that will be used by any given MMT run and only if they are not already installed. If desired, the databases can be installed prior to any mmt runs using the command "mmt databases". Use "mmt databases -h" to view available options allowing you to specify specific databases to install.

It is also possible to manually configure the databases using a json file, "db_config.json". An example is included in the root of the MMT folder. A full list of configurable databases is outlined below.

