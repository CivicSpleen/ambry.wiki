# Bundle Lifecycle

The design document describes a change to Ambry to make it easier ( possible ) to manage bundle entriely within the library, a change that is important to allow for programatic creation of bundles -- such as for scraping an entire open data repository -- and for editing bundles online with a web application. These changes will also me it easier to build bundles in a distributed fashion. 

As a result the library will be the the definitive, central location for bundle configuration, and bundles will be built from the library, rather than configuration files. 

Source bundles are installed into a library, and the build process uses the library configuration to build the bundle, getting all source and configuration from the library. The source bundle in the library gets updates when the built bundle is created. 

## Terms

- Library bundle. A bundle with its dataset record in the library 
- Build Bundle. A Sqlite bundle that is built from a source bundle. It holds the metadata for the dataset, but not the data.  
- Edit Bundle. A Source bundle, unpacked to files, for editing, Usually a directory with ``bundle.py`` and ``bundle.yaml``

## Development Lifecycle 

1. An Edit bundle is cloned from git.
2. The configuration of the Edit Bundle is loaded into the Library. If the developer changes the files, a watchdog program detects the changes to the Edit Bundle and loads the change into the Library, or the developer can force a re-synchronization
3. The build code uses the Library Bundle to create a Build Bundle
4. The build bundle creates partitions and build them, posibly on another machine or process. 
5. After the partition build completes, and changes to the partition state or table schema values is synchronized back to the Build Bundle. 
6. The build bundle is synchronized bac to the Library Bundle.
7. The Library Bundle is synced with the Edit Bundle.
8. The Edit bundle is committed to git. 

![](ambry-lifecycle.png)

## Build Bundles

Current build bundles have an internal directory structure, primarily a ``meta`` directory. The new ones will always be flat, with no subdirectories. The files that the the bundle uses and tracks are: 

- build.py: code file for building the bundle
- meta.py: code file for one-time manipulations. 
- bundle.yaml: main configuration
- meta.yaml: Main configuration, plus generated configuration
- schema.csv: tables and columns
- column_map.csv: Maps columns names from the source to the schema.  
- documentation.md: Auxiliary documentation






