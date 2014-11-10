### Pull up from Github
    mkdir -p ~/workspace/opendas/server ( Eclipse Workspace )
    cd ~/workspace/opendas/server
    git clone https://github.com/ASPerience/opendas-server.git  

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
    java -jar bin/opendas-server.jar config/opendas-server.conf