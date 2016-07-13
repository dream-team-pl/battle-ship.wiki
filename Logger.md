<strong>Logger: we are using log4j framework checkout the version in the main pom.xml file of the project</strong>

*    Adding the logger to the class : final static Logger logger = Logger.getLogger(classname.class);
*    It is better to use logger.debug to debug and write the method and the class name inside the message
*    It is better to use the logger.error(Object message, Throwable t) if exception chached
