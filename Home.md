# Welcome to the tinyMQ wiki!
## Requirements:

1. Java 8
2. Apache Maven - latest
3. Python 2.7
4. ZooKeeper 3.4.x

## Steps To Initiate the Cluster - 

Config.json can be updated with the IP and Port of the zookeeper, controller, and gateway.
Alternatively, you can manually start the cluster with the below steps.

### 1. Start Zookeeper - 
```
cd <zookeeper_directory>
sh bin/zkServer.sh start
```

For debugging in Zookeeper - 
```
sh bin/zkCli.sh
```

### 2. Start 1 Broker (For N brokers, run run.sh N times)
```
git clone git@github.com:hardikrakholiya/mq.git broker
cd broker
mvn clean install
sh run.sh &
sh run.sh &
sh run.sh &
sh run.sh &
cd ..
```

### 3. Start Gateway and Controller:
```
git clone git@github.com:hardikrakholiya/mq.git --branch=gateway gateway
cd gateway
pip install -r requirements.txt
python gateway_server.py config.json 
python controller.py config.json
```

### For testing the Messaging System:

##### 4. To Publish - 
```
python pub_test.py config.json <topic_name>
```

##### 5. To Subscribe - 
```
python sub_test.py config.json <topic_name>
```

##### Below are the publisher and subscriber APIs-

API used for publishing message into a topic- 
```
publisher = ga.gateway_api(IP, port, topic)
    publisher.pub(msg)
```

API used for subscribing to a queue-
```
consumer = ga.gateway_api(IP, port, topic)
    while True:
        msg = consumer.sub()
        if msg:
            print msg
```





