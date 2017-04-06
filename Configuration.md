## Configuring and starting jeeObserver server

First of all download jeeObserver_4_2_2 package from download page.

The jeeObserver server is the heart of the system and is included into jeeobserver.jar. The server receive and save all monitoring data and return them as statistics.

To run jeeObserver server you need only to put into classpath jeeobserver.jar

The server can be started in three different ways:

* **As web application:** Including jeeobserver-server.war in your application server.
* **As a java application:** Executing [JEEOBSERVER_PACKAGE]/server/bin/start.bat (or .sh if you use linux).
* **Manually inside a custom class:** Including jeeobserver.jar into classpath and creating an instance of server as shown below

`//Create jeeObserver server context. (start server)`
`JeeObserverServerContext.createInstance(5688);`

`//Wait for requests...`

`//Close jeeObserver server context. (stop server)`
`JeeObserverServerContext.close();`

Server configuration parameters:

* **JOS_SERVER_PORT:** The server port.
* **JOS_DATABASE_HANDLER:** Database handler class name. (Default: jeeobserver.server.FileDatabaseHandler) If you want you can create your own database handler implementing jeeobserver.server.DatabaseHandler interface
* **JOS_SAMPLING_PERIOD:** The statistics sampling period [DAY | HOUR | MINUTE | SECOND]. (Default: MINUTE)
* **JOS_STORAGE_PERIOD:** The time period after that statistics will be automaticalluy deleted [Value + ' ' + MONTH | DAY | HOUR | MINUTE]. (Default: 3 MONTH).
* **JOS_LOGGER_LEVEL:** The logger level [OFF | SEVERE | WARNING | INFO | FINE | FINER | FINEST | ALL]. (Default: INFO)
FileDatabaseHandler configuration parameters:

* **JOS_DATABASE_FILE_PATH:** File Database handler data folder. (Default: ./JEEOBSERVER_4_1)
EmailNotificationHandler configuration parameters:

* **JOS_NOTIFICATION_EMAIL_SMTP_HOST:** Email notification SMTP host.
* **JOS_NOTIFICATION_EMAIL_SMTP_PORT:** Email notification SMTP port.
* **JOS_NOTIFICATION_EMAIL_SMTP_USER:** Email notification SMTP username.
* **JOS_NOTIFICATION_EMAIL_SMTP_PASSWORD:** Email notification SMTP password.
* **JOS_NOTIFICATION_EMAIL_FROM_ADDRESS:** Email notification from address.
* **JOS_NOTIFICATION_EMAIL_FROM_NAME:** Email notification from name.
* **JOS_NOTIFICATION_EMAIL_CONTENT_TYPE:** Email notification content type [text/plain | text/html}. (Default: text/plain)
If the server is started as a web application these parameters are saved into properties file jeeobserver-server.properties (Example). 
The file must be included into classpath of the application server. For example:

Apache Tomcat 5.5: [SERVER_DIR]/common/classes/
Apache Tomcat 6.x, 7.x: [SERVER_DIR]/lib/
jBoss 4.x, 5.x: [SERVER_DIR]/server/[SERVER_TYPE]/conf/
Glassfish 2.x, 3.x: [SERVER_DIR]/domain/[DOMAIN]/lib/classes/
etc...
You can set these parameter also as system variables and if the server is started as a Java application, these parameters can be specified inside start.bat or start.sh script file.
