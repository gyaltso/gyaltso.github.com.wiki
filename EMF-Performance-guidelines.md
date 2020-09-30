# Options
//TODO: Brief descriptions about the load and save options.
## Save
* OPTION_CONFIGURATION_CACHE: Setting the value to `true` will ensure that a fresh instance of `org.eclipse.emf.ecore.xmi.impl.XMLString` and `org.eclipse.emf.ecore.xmi.impl.XMLSaveImpl$Escape`is not created every time you call save on an `XMLResource` instance. 

* OPTION_USE_CACHED_LOOKUP_TABLE

* OPTION_FLUSH_THRESHOLD
Many output streams implementations buffer the data before writing to the destination. It reduces the number of I/O operation calls, thus improving the performance of the save operation. 
In EMF, the value of this option is set to Integer.MAX_VALUE. You can control the buffer size by altering its value. Setting a lower value will reduce the memory requirement; however, it will slow down the save operation.

* OPTION_USE_FILE_BUFFER
This option is used to replace the memory buffer (explained above) with a physical file for buffering the data before writing to a destination. It can be useful for storing large files; however, it is slower than the default behavior of the buffered output stream.

## Load
* OPTION_DEFER_ATTACHMENT
* OPTION_DEFER_IDREF_RESOLUTION
* OPTION_USE_DEPRECATED_METHODS
* OPTION_USE_PARSER_POOL
* OPTION_USE_XML_NAME_TO_FEATURE_MAP

## Miscellaneous
* Caching intrinsic ID’s
* Caching URI’s