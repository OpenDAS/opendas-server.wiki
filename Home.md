### Pull up from Github
    mkdir -p ~/workspace/opendas/ ( Eclipse Workspace )
    cd ~/workspace/opendas/
    git clone https://github.com/OpenDAS/opendas-server.git server  

### Configuration
    JMSUrl: tcp://127.0.0.1:61616
    JMSUser:
    JMSPassword:
    JMSPoolNameExt: TALEND
    JMSPoolNameServer: DAS_SERVER
    JMSPoolNameClient: DAS_CLIENT

    -- debugMode, the debug mode indicates numerous additional information in logs. The value 1 activates this mode. 
    debugMode: 1

### Starting up
    cd ~/workspace/opendas/server/
    ant -buildfile build.xml
    java -jar bin/opendas-server.jar config/opendas-server.conf