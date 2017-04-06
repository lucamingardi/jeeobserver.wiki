## Configuring and starting jeeObserver server

First of all download jeeObserver_4_2_2 package from download page.

The jeeObserver server is the heart of the system and is included into jeeobserver.jar. The server receive and save all monitoring data and return them as statistics.

To run jeeObserver server you need only to put into classpath jeeobserver.jar

The server can be started in three different ways:

* **As web application:** Including jeeobserver-server.war in your application server.
* **As a java application:** Executing [JEEOBSERVER_PACKAGE]/server/bin/start.bat (or .sh if you use linux).
* **Manually inside a custom class:** Including jeeobserver.jar into classpath and creating an instance of server as shown below

    //Create jeeObserver server context. (start server)
    JeeObserverServerContext.createInstance(5688);
    
    //Wait for requests...
    
    //Close jeeObserver server context. (stop server)
    JeeObserverServerContext.close();