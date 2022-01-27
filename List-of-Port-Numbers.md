- [1. Sensor](#1-sensor)
  - [1.1 Snort](#11-snort)
- [2. Defense Center](#2-defense-center)
  - [2.1 MQTT (Mosquitto)](#21-mqtt-mosquitto)
  - [2.2 Confluent Platform (Kafka)](#22-confluent-platform-kafka)
  - [2.3 Spark](#23-spark)
  - [2.4 Hadoop](#24-hadoop)
  - [2.5 Cassandra & MongoDB](#25-cassandra--mongodb)
  - [2.6 Dashboard (Kaspa & Stevia)](#26-dashboard-kaspa--stevia)
  - [2.7 ELK (Elasticsearch, Logstash & Kibana)](#27-elk-elasticsearch-logstash--kibana)

# 1. Sensor

## 1.1 Snort

![Snort](https://user-images.githubusercontent.com/11935643/145680641-08b9778b-9b40-401a-9ab1-80bf64063c10.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker | Snort API | REST API | public | 5000 | REST API |
| Docker | Supervisor | supervisord | local | 9001 |   |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

# 2. Defense Center

## 2.1 MQTT (Mosquitto)

![Mosquitto](https://user-images.githubusercontent.com/11935643/145680851-64b21dfc-22dd-44ff-81ef-fa2813f4500b.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Mosquitto | MQTT Broker | public | 1883 |   |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.2 Confluent Platform (Kafka)

![Confluent Management](https://user-images.githubusercontent.com/11935643/145713845-cfeb0692-df8e-4c66-beec-7529d12adef0.png)
![Confluent DataFlow](https://user-images.githubusercontent.com/11935643/145713849-d483cbd2-b20b-468c-abe2-8f587f49a849.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker | Kafka Broker | Kafka Broker | public | 9092 |   |	
| Docker | Kafka Broker | Kafka Broker | docker | 29092 |   |
| Docker | Kafka Broker | REST API | docker | 8090 |   |	
| Docker | Kafka Broker | JMX | docker | random |   |	
| Docker | Schema Registry | Schema Registry | public | 8081 |   |	
| Docker | Schema Registry | JMX | docker | random |   |	
| Docker | Kafka Connect | Kafka Connect | public | 8083 |   |	
| Docker | Kafka Connect | JMX | docker | random |   |	
| Docker | REST Proxy | REST Proxy | public | 8082 | REST API |	
| Docker | REST Proxy | JMX | docker | random |   |	
| Docker | KSQL Server | KSQL Server | public | 8088 |   |	
| Docker | KSQL Server | JMX | docker | random |   |	
| Docker | Control Center | Control Center | public | 9021 | WEB UI |	
| Docker | Control Center | JMX | docker | random |   |	
| Docker | ZooKeeper | ZooKeeper | public | 2181 |   |	
| Docker | ZooKeeper | Admin Server | docker | 8080 |   |	
| Docker | ZooKeeper | JMX | docker | random |   |	

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.3 Spark

![Spark](https://user-images.githubusercontent.com/11935643/145717374-763e99e8-60bf-4450-a69f-30975562235d.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Spark |Spark Master | local | 7077 |   |	
| Host | Spark | Spark Master REST API | local | 6066 |   |	
| Host | Spark | Spark Master WEB UI | public | 8080 | WEB UI |
| Host | Spark | Spark Worker | public | random |   |	
| Host | Spark | Spark Worker WEB UI | public | 8084 | WEB UI, The default port is 8081. However, 8084 is set because 8081 to 8083 were occupied by others. |
| Host | Spark | Spark Application WEB UI | public | 4040 | WEB UI
| Host | Spark | Spark Application WEB UI | public | 4041,… | WEB UI, In case multiple application are running on the same host |
| Host | Spark | Spark Driver | public | random |   |	

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.4 Hadoop

![Hadoop](https://user-images.githubusercontent.com/11935643/147688172-323ad24f-173b-48c8-9bb8-570ebe3b7244.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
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

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.5 Cassandra & MongoDB

![Cassandra](https://user-images.githubusercontent.com/11935643/145719254-68059d88-b7a7-4aaf-941a-91a97488a3f3.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Cassandra | Cassandra | public | 9042 |   |	
| Host | Cassandra | Cassandra Storage | local | 7000 |   |	
| Host | Cassandra | JMX | local | 7199 |   |	
| Host | Cassandra | JMX | local | random |   |	
| Host | MongoDB | MongoDB | public | 27017 |   |	

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.6 Dashboard (Kaspa & Stevia)

![Dashboard](https://user-images.githubusercontent.com/11935643/145719251-e64ca3d1-34ad-4fad-8041-ef16c8c77517.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Kaspa | kaspaclient | public | 8800 | WEB UI, Port mapping to kaspaclient:5000 |
| Docker | Kaspa | kaspaservices | docker | 5000 |   |	
| Docker | Kaspa | kaspaclient | docker | 5000 |   |
| Host | Stevia	| Stevia | public | 1228 | WEB UI |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.7 ELK (Elasticsearch, Logstash & Kibana)

[ELK]

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker | Elasticsearch | REST API | public | 9200 | REST API |	
| Docker | Elasticsearch | Node | public | 9300 |   |
| Docker | Logstash | REST API | docker | 9600 | REST API |
| Docker | Kibana | Kibana | public | 5601 | WEB UI |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

[>> Back to HOME](https://github.com/Mata-Elang-Stable/DevelopersGuide/wiki/)