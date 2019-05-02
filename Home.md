# Welcome to the tinyMQ wiki!

## Steps To Initiate the Cluster - 

### 1. Start Zookeeper - 
`cd <zookeeper_directory>`
`sh bin/zkServer.sh start`
For debugging in Zookeeper - 
`sh bin/zkCli.sh`

### 2. Start Broker - 
git clone git@github.com:hardikrakholiya/mq.git
`sh run1.sh &`
`sh run2.sh &`
`sh run3.sh &`
`sh run4.sh &`

### 3. Start Gateway and Controller:
`git clone git@github.com:hardikrakholiya/mq.git`
`git checkout gateway`

#### Gateway:
`python gateway_server.py config.json `

#### Controller:
`python controller.py config.json`

### 4. To Publish - 
`python pub_test.py config.json <topic_name>`

### 5. To Subscribe - 
`python sub_test.py config.json <topic_name>`

