Many of the tools and analysis performed by MMT require specific databases to execute. MMT is capable of managing these databases and will do so itself by default. Though it isn't explicitly necessary, you can also install the databases without executing any of the MMT modules by simply calling...

`MMT databases --install`

...By default, the install command will only install the databases used for default MMT behavior. Some of the options for the MMT modules require other databases not installed by default. For example, if you want to include a blast to NR step as part of an MMT annotation run, then you can install the databases by using a flag for that database. For example...

`MMT databases -nr`

...By default, a call to MMT databases will not reinstall any databases. To reinstall databases, use the -reinstall flag.

MMT also allows the user to manually install databases themselves, in which case the user will need to add the database they installed to a db_config.json file. This feature is particularly useful if you already have copies of the databases prior to installing MMT. The config file itself is json formatted. An example config file can be found below detailing the keys and expected values for each of the keys in the json formatted dictionary.

`to do. add example file`