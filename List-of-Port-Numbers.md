# 1. Sensor

![Snort](https://user-images.githubusercontent.com/11935643/145680641-08b9778b-9b40-401a-9ab1-80bf64063c10.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker | Snort API | REST API | public | 5000 |   |
| Docker | Supervisor | supervisord | local | 9001 |   |

# 2. Defense Center

## 2.1 MQTT

![Mosquitto](https://user-images.githubusercontent.com/11935643/145680851-64b21dfc-22dd-44ff-81ef-fa2813f4500b.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Mosquitto | MQTT Broker | public | 1883 |   |

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker 1 | Kafka Broker | Kafka Broker | public | 9092 |   |	
| Docker 1 | Kafka Broker | Kafka Broker | docker | 29092 |   |
| Docker 1 | Kafka Broker | REST API | docker | 8090 |   |	
| Docker 1 | Kafka Broker | Kafka JMX | docker | random |   |	
| Docker 1 | Schema Registry |	Schema Registry | public | 8081 |   |	
| Docker 1 | Schema Registry | Schema Registry JMX | docker | random |   |	
| Docker 1 | Kafka Connect | Kafka Connect | public | 8083 |   |	
| Docker 1 | Kafka Connect | Kafka Connect JMX | docker | random |   |	
| Docker 1 | REST Proxy | REST Proxy | public | 8082 |   |	
| Docker 1 | REST Proxy | REST Proxy JMX | docker | random |   |	
| Docker 1 | KSQL Server | KSQL Server | public | 8088 |   |	
| Docker 1 | KSQL Server | KSQL Server JMX | docker | random |   |	
| Docker 1 | Control Center | Control Center | public | 9021 |   |	
| Docker 1 | Control Center | Control Center JMX | docker | random |   |	
| Docker 1 | ZooKeeper | ZooKeeper | public | 2181 |   |	
| Docker 1 | ZooKeeper | Admin Server | docker | 8080 |   |	
| Docker 1 | ZooKeeper | ZooKeeper JMX | docker | random |   |	
| Host | Spark |Spark Master | local | 7077 |   |	
| Host | Spark | Spark Master REST API | local | 6066 |   |	
| Host | Spark | Spark Master WEB UI | public | 8080 | WEB UI |
| Host | Spark | Spark Worker | public | random |   |	
| Host | Spark | Spark Worker WEB UI | public | 8084 | WEB UI, The default port is 8081. However, 8084 is set because 8081 to 8083 were occupied by others. |
| Host | Spark | Spark Application WEB UI | public | 4040 | WEB UI
| Host | Spark | Spark Application WEB UI | public | 4041,… | WEB UI, In case multiple application are running on the same host |
| Host | Spark | Spark Driver | public | random |   |	
| Host | Hadoop YARN | Resource Manager WEB UI | public | 8089 | WEB UI |
| Host | Hadoop YARN | Node Manager WEB UI | public | 8042 | WEB UI |
| Host | Hadoop YARN | Capacity Scheduler | public | 8030 |   |	
| Host | Hadoop YARN | Resource Tracker | public | 8031 |   |	
| Host | Hadoop YARN | Resource Localization | public | 8040 |   |	
| Host | Hadoop YARN | Node Manager | public | random |   |	
| Host | Hadoop YARN | Resource Manager | local | 8032 |   |	
| Host | Hadoop YARN | Admin Interface | public | 8033 |   |	
| Host | Hadoop MapReduce | MapReduce | public | 13562 |   |	
| Host | HDFS |	NameNode WEB UI | public | 9870 | WEB UI |
| Host | HDFS | DataNode WEB UI | public | 9864 | WEB UI |
| Host | HDFS | NameNode | public | 9000 |   |	
| Host | HDFS | DataNode for Data Transfer | public | 9866 |   |	
| Host | HDFS | DataNode for IPC | public | 9867 |   |	
| Host | HDFS | Secondary NameNode WEB UI | public | 9868 | WEB UI |
| Host | HDFS | DataNode Proxy | local | random |   |	
| Host | Cassandra | Cassandra | public | 9042 |   |	
| Host | Cassandra | Cassandra Storage | local | 7000 |   |	
| Host | Cassandra | Cassandra JMX | local | 7199 |   |	
| Host | Cassandra | Cassandra JMX | local | random |   |	
| Host | MongoDB | MongoDB | public | 27017 |   |	
| Host | Dashboard | kaspaclient | public | 8000 | Port forwarding to kaspaclient:5000 |
| Docker 2 | kaspaservices | kaspaservices | docker | 5000 |   |	
| Docker 2 | kaspaclient | kaspaclient | public | 5000 |   |
| Host | Stevia	| Stevia | public | 1228 |   |