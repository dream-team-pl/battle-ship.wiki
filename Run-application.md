after mvn clean install in the root directory of these application run by the embeded tomcat. 

Create an alias to run : 
for example: alias runb='java -agentlib:jdwp=transport=dt_socket,server=y,address=8000,suspend=n -jar battleship-service/target/dependency/webapp-runner.jar battleship-service/target/battleship-service-1.0.war'