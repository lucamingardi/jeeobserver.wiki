jeeObserver 4.2 is a tool used to monitor java web applications performance and measure CPU and memory usage of Java Virtual Machine.

Main features:

* J2EE application servers CPU and Memory usage monitoring.
* Java applications tuning finding performance bottlenecks.
* Monitor JSF actions performance.
* Monitor EJB invocations performance.
* Monitor JPA/Hibernate persistent entities and JPQL queries.
* Monitor Servlets performance.
* Trace HTTP sessions created on server.
* Monitor hard disks usage.
* Send automatic notifications by email.

JeeObserver consists of a server that receives all monitoring requests and save statistics. JeeObserver server can be started as a simple java application or can be included as a web application into an application server. Read more...

Monitored applications, through jeeObserver library, send to jeeObserver server all monitoring data.

All data persisted by the jeeObserver server will be analyzed by jeeObserver GUI. Read more... 
Jeeobserver also provides communication interfaces to the server, this way everyone can use the result of statistics within their classes.

You can deploy many monitored applications to different application servers. 
These applications can send monitoring data to one or more jeeObserver server. 
You can have a single GUI to connect to all jeeObserver servers.

Default database hadler save statistics data into a specified directory on the machine where jeeObserver server is running.
