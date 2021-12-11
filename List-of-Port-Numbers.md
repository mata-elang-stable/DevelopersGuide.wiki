1. Sensor

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Snort | REST API | public | 5000 | Pass through to Snort:5000 |
| Host | Supervisor | supervisord | local | 9001 | Pass through to Supervisor:9001 |
| Docker | Snort | REST API | public | 5000 |   |
| Docker | Supervisor | supervisord | local | 9001 |   |

2. Defense Center

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Mosquitto | Mosquitto | public | 1883 |   |
| Host | Confluent Platform | Kafka Broker | public | 9092 | Port forwarding to Kafka Broker:9092 |
| Host |   | Schema Registry | public | 8081 | Port forwarding to Schema Registry:8081 |
| Host |   | REST Proxy | public | 8082 | Port forwarding to REST Proxy:8082 |
| Host |   | Kafka Connect | public | 8083 | Port forwarding to Kafka Connect:8083 |
| Host |   | KSQL Server | public | 8088 | Port forwarding to KSQL Server:8088 |
| Host |   | ZooKeeper | public | 2181 | Port forwarding to ZooKeeper:2181 |
| Host |   | Control Center | public | 9021 | WEB UI, Port forwarding to Control Center:9021 |
| Docker | Kafka Broker | Kafka Broker | public | 9092 |   |	
| Docker |   | Kafka Broker | docker | 29092 |   |
| Docker |   | REST API | docker | 8090 |   |	
| Docker |   | Kafka JMX | docker | random |   |	
| Docker | Schema Registry |	Schema Registry | public | 8081 |   |	
| Docker |   | Schema Registry JMX | docker | random |   |	
| Docker | Kafka Connect | Kafka Connect | public | 8083 |   |	
| Docker |   | Kafka Connect JMX | docker | random |   |	
| Docker | REST Proxy | REST Proxy | public | 8082 |   |	
| Docker |   | REST Proxy JMX | docker | random |   |	
| Docker | KSQL Server | KSQL Server | public | 8088 |   |	
| Docker |   | KSQL Server JMX | docker | random |   |	
| Docker | Control Center | Control Center | public | 9021 |   |	
| Docker |   | Control Center JMX | docker | random |   |	
| Docker | ZooKeeper | ZooKeeper | public | 2181 |   |	
| Docker |   | Admin Server | docker | 8080 |   |	
| Docker |   | ZooKeeper JMX | docker | random |   |	
| Host | Spark |Spark Master | local | 7077 |   |	
| Host |   | Spark Master REST API | local | 6066 |   |	
| Host |   | Spark Master WEB UI | public | 8080 | WEB UI |
| Host |   | Spark Worker | public | random |   |	
| Host |   | Spark Worker WEB UI | public | 8084 | WEB UI, The default port is 8081. However, 8084 is set because 8081 to 8083 were occupied by others. |
| Host |   | Spark Application WEB UI | public | 4040 | WEB UI
| Host |   | Spark Application WEB UI | public | 4041,… | WEB UI, In case multiple application are running on the same host |
| Host |   | Spark Driver | public | random |   |	
| Host | Hadoop YARN | Resource Manager WEB UI | public | 8089 | WEB UI |
| Host |   | Node Manager WEB UI | public | 8042 | WEB UI |
| Host |   | Capacity Scheduler | public | 8030 |   |	
| Host |   | Resource Tracker | public | 8031 |   |	
| Host |   | Resource Localization | public | 8040 |   |	
| Host |   | Node Manager | public | random |   |	
| Host |   | Resource Manager | local | 8032 |   |	
| Host |   | Admin Interface | public | 8033 |   |	
| Host | Hadoop MapReduce | MapReduce | public | 13562 |   |	
| Host | HDFS |	NameNode WEB UI | public | 9870 | WEB UI |
| Host |   | DataNode WEB UI | public | 9864 | WEB UI |
| Host |   | NameNode | public | 9000 |   |	
| Host |   | DataNode for Data Transfer | public | 9866 |   |	
| Host |   | DataNode for IPC | public | 9867 |   |	
| Host |   | Secondary NameNode WEB UI | public | 9868 | WEB UI |
| Host |   | DataNode Proxy | local | random |   |	
| Host | Cassandra | Cassandra | public | 9042 |   |	
| Host |   | Cassandra Storage | local | 7000 |   |	
| Host |   | Cassandra JMX | local | 7199 |   |	
| Host |   | Cassandra JMX | local | random |   |	
| Host | MongoDB | MongoDB | public | 27017 |   |	
| Host | Dashboard | kaspaclient | public | 8000 | Port forwarding to kaspaclient:5000 |
| Docker | kaspaservices | kaspaservices | docker | 5000 |   |	
| Docker | kaspaclient | kaspaclient | public | 5000 |   |
| Host | Stevia	| Stevia | public | 1228 |   |