# JetFuelExecute wiki
A Flexible and Dynamic RPC Framework over a Highly Performant Journaled Message Bus.

JetFuelExecute allows a process to publish a function on AMPS which can be called by any other process connected to the AMPS. This is an excellent implementation of a request / response design pattern. This is the most fundamental task for most applications. When one process has to tell another process to do something and report back.

JetFuelExecute takes care of all message and type conversions. JetFuelExecute uses AMPS as the message bus so you can easily look at the fields of the original request and its response. This simplifies the life of developers and support staff who constantly have to debug production issues.

# Getting Started

To run JetFuelExecute you need the following
1. Amps broker version greater than 5.0.x.x
2. Amps config for JetFuelExecute. This can be found in th gitHub project under /config/JETFUEL-Primary.xml
3. JetFuelExecute jar. This can be found in th gitHub project under /releases/
4. Server sample code. This can be found in th gitHub project under JetFuelExecute/src/main/java/headfront/jetfuel/execute/example/JetFuelExecuteServer.java
5. Client sample code. This can be found in th gitHub project under JetFuelExecute/src/main/java/headfront/jetfuel/execute/example/JetFuelExecuteClient.java

Steps to get sample running
1. Start up amps server with the config under /config/JETFUEL-Primary.xml
2. Create a project with these dependencies
      compile("com.fasterxml.jackson.core:jackson-core:2.6.0-rc2")
      compile("com.fasterxml.jackson.core:jackson-databind:2.6.0-rc2")
      compile(group: 'org.apache.logging.log4j', name: 'log4j-api', version: '2.1') { exclude group: '*' }
      compile(group: 'org.apache.logging.log4j', name: 'log4j-core', version: '2.1') { exclude group: '*' }
      compile(group: 'org.apache.logging.log4j', name: 'log4j-slf4j-impl', version: '2.1') { exclude group: '*' }
      compile(group: 'org.apache.logging.log4j', name: 'log4j-jcl', version: '2.1') { exclude group: '*' }
      compile(group: 'org.apache.logging.log4j', name: 'log4j-1.2-api', version: '2.1') { exclude group: '*' }
      compile(group: 'org.slf4j', name: 'slf4j-api', version: '1.7.8') { exclude group: '*' }
3. Add amps_client jar to your project from JetFuelExecute/libs/amps_client.jar
4. Add JetFuelExecute jar to your project from JetFuelExecute/releases/JetFuelExecute-1.11.jar
5. Copy Server code from /src/main/java/headfront/jetfuel/execute/example/JetFuelExecuteServer.java
6. Copy Client coder from src/main/java/headfront/jetfuel/execute/example/JetFuelExecuteClient.java
7. Run JetFuelExecuteServer
8. Run JetFuelExecuteClient

This should work straight away. Any issues please contact me at deepakcdo@gmail.com

