### Abstract:

One of the main goals of the Stratpsphere [1] Project is to create a common framework that makes Big Data looks tiny and – most importantly – to create tools to support parallel development of big data analytics.

In this paper, we attempt to provide a design and the architecture of geo-spatial processing library for web applications based on Stratpsphere [1] framework. Our approach, in addition to offer geospatial processing, also includes machine learning and geo data visualization which are essential, especially when developing geo-web applications.


# Review of geo data services : 
Spatial data services have been thoroughly used in numerous research and commercial projects. There are many  applications to perform GIS processing, we can distinguish different types of technologies around GIS Processing.

1. **GIS Databases**: like ArcGIS [2], PostGIS [3], ArcSDE [4], Oracle Spatial [5]. These Geospatial databases allow centralized access to, and processing of, geospatial data through query languages such as SQL.


2. **Simulation Tools**: like UrbanSim [6], which is a  simulation tool for growth models.

3. **GIS Analysis Tools**: These tools are used by data scientists to analyze data, mainly in desktop environment.  like: PySal [7], GeoDa [8]. 

4. **GIS Libraries** : 
There are many libraries that have been developed to determine geospatial processing operations using a specific programming language. The most used libraries are: 
* **Java Topology Suite** [9]: written in Java
* **The Geometry Engine** [10]: Open Source (GEOS) library is a C++ port of the JTS that also provides a C interface.
* **PostGIS**[3]: is implemented using the GEOS library
* **NetTopologySuite** [11]: developed for .Net Platform. 

There are different approaches to Parallel GIS Processing
* **HadoopGIS**: uses the open source Hadoop map/reduce framework.
* **ClusterGIS** : uses the MPI5 message passing library.


# Spatial Data Processing Library :

Many developers will agree with the firm position that quality libraries are available for a variety of languages, there is no need to re-implement the functionality they provide, but this statement could be taken with a grain of salt. However, most approaches applied to GIS processing libraries are not using parallel processing that allow us to overcome the limitations of single machine implementation and speed data processing. As the data becomes larger and the analysis more complex, they become unable to perform the required processing in a reasonable time, if at all.



**Objectives:**
   * Create a new library of Geo Data Processing.
   * Provide an interactive way to mine geo data graphically. 
   * Build Machine Learning Algorithms for spatial geo data 

**Benefits:**
   * With this lib, we will enable an efficient way to process geo data  using parallelism capabilities.
   * Including an user friendly UI will be highly benefited for the user productivity and the learning process. Users can easily manipulate geo data and apply algorithms. 

**Goals and Deliverables:**
   * geo-spatial processing library project 
   * Source code with technical wiki in Stratpsphere
   * Module information page along with user guide in Stratpsphere wiki


# Development Plan:

1. **Spatial Data Model** : 
Implementing all the geometric object with basic methods  

   * **Geographic geometry types**:
      * Point
      * LineString
      * Polygon, Triangle
      * Circle
      * GeometryCollection, MultiPoint, MultiLineString, and MultiPolygon

   * **GPS types**:
      * GPSData
      * Route
      * Track

2. **Spatial Data Operations** : 
The spatial data model is accompanied by a group of natural language relationships between geometric objects, like: 
 * Equals
 * Disjoint 
 * joins
 * Intersects
 * Touches
 * Crosses
 * Within
 * Contains
 * Overlaps
 * Relate

3. **Spatial analysis:** The spatial data model is accompanied by a Spatial analysis methods like :
 * Distance
 * Buffer
 * Intersection
 * Union 
 * Difference 

4. **Spatial Data Transfer:** These methods are designed to be a robust way of transferring earth-referenced spatial data between dissimilar computer systems with the potential for no information loss.
Any object that provides the Geo-like can be adapted and used as a geometry object.

   * Serialize and deserialize geometries:
      * WKT (Well-known text)
      * WKB (Well-known binary)
      * GeoJSON
      * Spatial4n/Spatial4j shape strings
   * Serialize and deserialize GPS files:
      * GPX
      * NMEA 
      * IGC 
      * Garmin Flightplan 
      * SkyDemon flightplan 
      * PocketFMS flightplan 

5. **Reading Records:** Import methods to read spatial data and convert it to spatial data types from shape files like: 
  * OSM file
  * Shp geometry file 
  * dbf file.

6. **Coordinate Systems:**
A coordinate system is simply put a way of describing a spatial property relative to a center. There is more than one way of doing this:
 * Geocentric coordinate system
 * Spherical or Geographic coordinate system
 * Cartesian coordinate system
We provide an implementation of every system and converter from one to others.
7. **GUI Interface:**
Build a user friendly UI, geometry objects visualization to offer better understanding of the data we manipulate. 
8. **Machine Learning Algorithms:**
I can coordinate with people in "Machine Learning Project" to integrate their work in this library.
Most important algorithms : 
 * Neighborhood: Nearest points .. etc
 * Clustering Algorithms : K-Means, DB-Scan, .. etc  
9. **Test Units:** 
Provide test units to maintain testability of the project. 

#Technological Choices: 
* **Programming Language**: Scala [12], to implement our algorithms. Scala is a nice language.  It is "multi-paradigm," supporting object-oriented programming and functional programming idioms. 
* **Web Development**: Scala/Play Framework [13], to build our web interface. 
* **Visualization Tools**: 
  * JS/D3.JS [14] : To build geometric collections, an map interface to apply algorithms.  

* **Performance**: We use Akka [15]. 
Akka : Akka is an actor based, event-driven framework for building highly concurrent, reliable applications. 
they allow non-blocking, CPU-effective asynchronous programming but they feel like imperative, single-threaded programming. It's the best choice to build parallel processing lib. 

Akka is better then Java Threads, because:     

   * Concurrency is intrinsically difficult.
   * Concurrency with threads is really difficult.
   * More distributed systems and multi-core processors mean we need to be able to support more concurrency.
   * The growth of big data applications also demands more effective use of concurrency to cope with all that extra processing (you can't do everything in Hadoop).
   * We need to make concurrency simpler in order to build robust, scalable, maintainable systems.
   * Akka offers a way to achieve this.

Who is using Akka 
http://www.typesafe.com/company/casestudies 


[1]: http://stratosphere.eu/
[2]: https://www.arcgis.com/features/
[3]: http://postgis.net/
[4]: http://www.esri.com/software/arcgis/arcsde
[5]: http://www.oracle.com/technetwork/database/options/spatialandgraph/overview/index.html
[6]: http://www.urbansim.org/Main/WebHome
[7]: http://pysal.readthedocs.org/en/v1.7/
[8]: https://geodacenter.asu.edu/software/downloads
[9]: http://tsusiatsoftware.net/jts/main.html
[10]: http://trac.osgeo.org/geos/
[11]: https://code.google.com/p/nettopologysuite/ 
[12]: http://www.scala-lang.org/
[13]: http://www.playframework.com/
[14]: http://d3js.org/
[15]: http://akka.io/