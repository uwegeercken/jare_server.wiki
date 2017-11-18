Welcome to the jare_server wiki!

#### General
This repository contains additional files which are required to run the JaRE - Java Rule Engine in server mode.

You will need the server.properties file which contains details about the server, port, type of output and more. Download the file here and edit it according to your settings.

If you ouput to a text file, then you will need the template files as well. The server uses the Apache Velocity template engine
to render the output. Download the Apache Velocity jar file that is required to generate the output.

If you output to mongodb, then you will need a mongodb server installed. You will also need the mongodb jdbc jar file so the
ruleengine server can connect to the database.

And you will also need the JaRE library, which can be obtained from my other repository.

#### Running the server
Then run the server like this:

**java -cp jare0.79.jar com.datamelt.server.RuleEngineServer /home/uwe/development/quality_checks/server.properties**

If you output to a file or mongodb, add the required jar files to the classpath argument above.

Once running, the server will wait for connections from clients. A client is e.g. implemented in a Pentaho Data Integration (PDI) plugin, so that an ETL transformation can connect to the server running the ruleengine. The ETL process then simply sends the data to the server and it executes the rules against the data.

Note that there is an example shell script available to run the server. And there is also a shell script to send messages to the server.
