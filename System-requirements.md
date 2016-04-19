## System requirements
* Java 1.7.0 - platform server is configured with Java(TM) SE Runtime Environment (build 1.7.0_80-b15)
* Apache Tomcat >= 7.0
* GDAL/OGR Java SWIG bindings >= 1.11.0
* Apache Lucene >= 5.4
* PostgreSQL >= 9.4.7
* PostGIS >= 2.2.1
* pgRouting >= 2.2.0

## Installation

Installation will be handled by the platform installation script...

* The main installation consists of copying the openapi.war deployment package to the auto-deploy directory on a running Tomcat instance
* It is necessary to add a shared gdal class loader into the shared class path loader of Tomcat
* In addition it is necessary to install GDAL on the server including the Java SWIG bindings
* It is necessary to alter the classpath of Tomcat so that the *jni.so files and gdal.jar may be found 