# Description:
An object should never be marked as internal when all its parents are marked as external.
Some analyzers do not apply this rule to all cases, and this can lead to false violations. 

The purpose of this extension is to mark as external all objects : 
* belonging to a certain set of metamodel types (configurable)
* that have all their root ancestors external (a root is an object that has no parent)

The set of types can be defined in option 'com.castsoftware.labs.tools.externalmarker:PROCESSED_TYPES' in table SYS_SITE_OPTIONS of the Local Base as a list of type IDs. 
To insert the desired list of type IDs into this table, use procedure SYS_SET_OPTION :
 
`select SYS_SET_OPTION('com.castsoftware.labs.tools.externalmarker:PROCESSED_TYPES', '975, 976, 977, 978');`

If the option is not present or the list is empty, then default types will be processed. 
The default types in 1.0.0 are : 
* Java Instantiated Class (975)
* Java Instantiated Interface (976) 
* Java Instantiated Method (977)
* Java Instantiated Constructor (978)

Please note that the option value overrides the default types. If you want to keep the default types in addition to other types, you must add them to the list

# CAST AIP compatibility
This extension is meant for use on Cast AIP 8.2 or 8.3.
It may work with older versions but was not tested.

# Supported DBMS servers
In 1.0.0, only CSS2 and CSS3 are supported

# Download and installation instructions
Please see: [Extension Download and Installation](https://doc.castsoftware.com/display/DOCEXTDRAFT/Extension+download+and+installation)

# What results can you expect?
All the objects belonging to the set of types described above that have no internal root ancestor will be marked as external. This can result in a reduction of false violations on those objects.

# Release Notes
In version 1.0.0,
The RDBMS supported are :
* CSS2 
* CSS3 

The default metamodel types are : 
* Java Instantiated Class (975)
* Java Instantiated Interface (976)
* Java Instantiated Method,(977)
* Java Instantiated Constructor (978)