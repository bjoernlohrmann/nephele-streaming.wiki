This is a little planning page for the upcoming release

## Changelog
### Scala Programming Interface
2 sentences

### Yarn Support
Stratosphere now runs ontop of a Yarn Cluster.

### Iterations

### Miscellaneous 
* A new web frontend to monitor the progress and status of running jobs
* The configuration of Stratosphere has been changed to YAML
* HBase support
* Availability in Sonatype Snapshot Repository
* Stability and Usability improvements with many bug fixes.

## Migration guide

FileInputFormat.FILE_PARAMETER_KEY has been removed. use the `setFilePath()` method on the format.