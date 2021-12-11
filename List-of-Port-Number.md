1. Sensor

| Network | Product | Service |	Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Snort | REST API | public | 5000 | Pass through to Snort:5000 |
|   | Supervisor | supervisord | local | 9001 | Pass through to Supervisor:9001 |
| Docker | Snort | REST API | public | 5000 |   |
|   | Supervisor | supervisord | local | 9001 |   |

2. Defense Center

| Network | Product | Service |	Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Mosquitto | Mosquitto | public | 1883 |   |
| Host | Confluent Platform | Kafka Broker | public | 9092 | Port forwarding to Kafka Broker:9092 |
|   |   | Schema Registry | public | 8081 | Port forwarding to Schema Registry:8081 |
|   |   | REST Proxy | public | 8082 | Port forwarding to REST Proxy:8082 |
|   |   | Kafka Connect | public | 8083 | Port forwarding to Kafka Connect:8083 |
|   |   | KSQL Server | public | 8088 | Port forwarding to KSQL Server:8088 |
|   |   | ZooKeeper | public | 2181 | Port forwarding to ZooKeeper:2181 |
|   |   | Control Center | public | 9021 | WEB UI, Port forwarding to Control Center:9021 |
| Docker | Kafka Broker | Kafka Broker | public | 9092 |   |	
|   |   | Kafka Broker | docker | 29092 |   |
|   |   | REST API | docker | 8090 |   |	
|   |   | Kafka JMX | docker | random |   |	
|   | Schema Registry |	Schema Registry | public | 8081 |   |	
|   |   | Schema Registry JMX | docker | random |   |	
|   | Kafka Connect | Kafka Connect | public | 8083 |   |	
|   |   | Kafka Connect JMX | docker | random |   |	
|   | REST Proxy | REST Proxy | public | 8082 |   |	
|   |   | REST Proxy JMX | docker | random |   |	
|   | KSQL Server | KSQL Server | public | 8088 |   |	
|   |   | KSQL Server JMX | docker | random |   |	
|   | Control Center | Control Center | public | 9021 |   |	
|   |   | Control Center JMX | docker | random |   |	
|   | ZooKeeper | ZooKeeper | public | 2181 |   |	
|   |   | Admin Server | docker | 8080 |   |	
|   |   | ZooKeeper JMX | docker | random |   |	
| Host | Spark |Spark Master | local | 7077 |   |	
|   |   | Spark Master REST API | local | 6066 |   |	
|   |   | Spark Master WEB UI | public | 8080 | WEB UI |
|   |   | Spark Worker | public | random |   |	
|   |   | Spark Worker WEB UI | public | 8084 | WEB UI, The default port is 8081. However, 8084 is set because 8081 to 8083 were occupied by others. |
|   |   | Spark Application WEB UI | public | 4040 | WEB UI
|   |   | Spark Application WEB UI | public | 4041,… | WEB UI, In case multiple application are running on the same host |
|   |   | Spark Driver | public | random |   |	
| Host | Hadoop YARN | Resource Manager WEB UI | public | 8089 | WEB UI |
|   |   | Node Manager WEB UI | public | 8042 | WEB UI |
|   |   | Capacity Scheduler | public | 8030 |   |	
|   |   | Resource Tracker | public | 8031 |   |	
|   |   | Resource Localization | public | 8040 |   |	
|   |   | Node Manager | public | random |   |	
|   |   | Resource Manager | local | 8032 |   |	
|   |   | Admin Interface | public | 8033 |   |	
| Host | Hadoop MapReduce | MapReduce | public | 13562 |   |	
| Host | HDFS |	NameNode WEB UI | public | 9870 | WEB UI |
|   |   | DataNode WEB UI | public | 9864 | WEB UI |
|   |   | NameNode | public | 9000 |   |	
|   |   | DataNode for Data Transfer | public | 9866 |   |	
|   |   | DataNode for IPC | public | 9867 |   |	
|   |   | Secondary NameNode WEB UI | public | 9868 | WEB UI |
|   |   | DataNode Proxy | local | random |   |	
| Host | Cassandra | Cassandra | public | 9042 |   |	
|   |   | Cassandra Storage | local | 7000 |   |	
|   |   | Cassandra JMX | local | 7199 |   |	
|   |   | Cassandra JMX | local | random |   |	
| Host | MongoDB | MongoDB | public | 27017 |   |	
| Host | Dashboard | kaspaclient | public | 8000 | Port forwarding to kaspaclient:5000 |
| Docker| kaspaservices | kaspaservices | docker | 5000 |   |	
|   | kaspaclient | kaspaclient | public | 5000 |   |
| Host | Stevia	| Stevia | public | 1228 |   |