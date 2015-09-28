Log4Jdbc is a JDBC proxy which intercepts passsing through the jdbc driver and logging them. It is compatible with Java 1.3+ and almost every SQL driver (MySQL, Oracle, DB2, ...).
It can log every SQL queries passing through the driver, their result in a neat table, execution time for each JDBC operation (queriy, transaction, batch). 
You can also configure and filter the queries that are to be logged, and where you log them.
Also you can easily add your own logging implementation thanks to the API.

Output Example
==============

Fri Jan 16 17:23:51 CET 2015 - WorkerThread#1[10.0.2.21:65514]
1. Total 6

Query Number : 20 - State : STATE_EXECUTE - Result Count : 4
Transaction Number : 16 - State : STATE_EXECUTE

SELECT ID, CODE, LABEL
    FROM T_TABLE 
    WHERE ID = '564a7c7ec0a8281012fda830a6f7826d' AND CODE = 'FOR';

|---------------------------------|---------------------|---------------|
|ID_MOT_CLE                       |CD_TYPE_RATTACHEMENT |VA_LIBELLE     |
|---------------------------------|---------------------|---------------|
|57a40fdec0a8280e16dfcca34dafffde |FOR                  |Lorem           |
|57a40fdfc0a8280e16dfcca39f580f7f |FOR                  |Ipsum            |
|57a40fe0c0a8280e16dfcca330316476 |FOR                  |Dolor sit      |
|57a40fe0c0a8280e16dfcca3b4e16de6 |FOR                  |amet           |
|---------------------------------|---------------------|---------------|


Usage
===============

- In your datasource configuration file, change your jdbc driver to fr.ms.log4jdbc.Driver :
    com.mysql.jdbc.Driver => fr.ms.log4jdbc.Driver
    
- change the beginning of the url of the datasource to jdbc:log4jdbc :
    jdbc:mysql://.... => jdbc:log4jdbc:mysql://....
- Add the following dependency to the pom.xml file :
    
    <dependency>
        <groupId>com.github.marcosemiao.log4jdbc</groupId>
        <artifactId>log4jdbc-file</artifactId>
        <version>0.1.0</version>
    </dependency>

- That's it. Log4JDBC will log everything to your application standard output.

Configuration
=============

You can configure Log4JDBC through a .properties file. To do so two ways are available :

- Create a file named log4jdbc.properties in your Classpath
- Add the "-Dlog4jdbc.file=path/to/file" to the VM Args of your application

The following options are available:

Option                                     Description
log4jdbc.file                             Where the logs are written. Default is the standard output, but you can set a path to a file, e.g c:/tmp/app-sql.log
log4jdbc.request.sql.style                 Format the sql queries (true/false)
log4jdbc.request.sql.all                 If true, logs every sql queries (SELECT, INSERT, UPDATE etc...) including queries in a transaction/batch
log4jdbc.request.sql.execute             If true, logs every query that is in a transaction
log4jdbc.request.sql.batch                 If true, logs every query that is in a batch
log4jdbc.request.sql.select             If true, logs only SELECT queries
log4jdbc.request.sql.select.resultset     If true, logs the result of a SELECT query. Potentially very verbose.
log4jdbc.request.sql.insert             If true, logs only INSERT queries
log4jdbc.request.sql.update             If true, logs only UPDATE queries
log4jdbc.request.sql.delete             If true, logs only DELETE queries
log4jdbc.request.sql.create             If true, logs only CREATE queries


StackTrace
==========

Log4JDBC also displays the stacktrace from which a query is called.

Following options are available :

Option                                    Description
log4jdbc.stacktrace                     If true, logs the stacktrace for each query
log4jdbc.stacktrace.start.packages         List the packages that you want to see in the stacktrace, separated with a "," char. Example : fr.test,fr.super,fr.app