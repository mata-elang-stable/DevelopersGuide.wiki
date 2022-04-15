- [1. Sensor](#1-sensor)
  - [1.1 Snort](#11-snort)
- [2. Defense Center](#2-defense-center)
  - [2.1 MQTT (Mosquitto)](#21-mqtt-mosquitto)
  - [2.2 Confluent Platform (Kafka)](#22-confluent-platform-kafka)
  - [2.3 Spark & KaspaCore](#23-spark--kaspacore)
  - [2.4 Hadoop](#24-hadoop)
  - [2.5 Cassandra](#25-cassandra)
  - [2.6 ELK (Elasticsearch, Logstash & Kibana)](#26-elk-elasticsearch-logstash--kibana)
  - [2.7 Zabbix](#27-zabbix)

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
![Confluent DataFlow](https://user-images.githubusercontent.com/11935643/163187521-c4da29dc-9eaf-4f35-92f0-663b367f5df9.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker | Kafka Broker | Kafka Broker | public | 9092 |   |	
| Docker | Kafka Broker | Kafka Broker | docker | 29092 |   |
| Docker | Kafka Broker | JMX | public | 9101 |   |	
| Docker | Schema Registry | Schema Registry | public | 8081 |   |	
| Docker | Kafka Connect | Kafka Connect | public | 8083 |   |	
| Docker | REST Proxy | REST Proxy | public | 8082 | REST API |	
| Docker | KSQL Server | KSQL Server | public | 8088 |   |	
| Docker | Control Center | Control Center | public | 9021 | WEB UI |	
| Docker | ZooKeeper | ZooKeeper | public | 2181 |   |	

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.3 Spark & KaspaCore

![Spark](https://user-images.githubusercontent.com/11935643/163191955-0f1e8d6a-4669-4cd7-a605-eed8275181a1.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Spark |Spark Master | local | 7077 |   |
| Host | Spark | Spark Master WEB UI | public | 8080 | WEB UI |
| Host | Spark | Spark Worker | public | random |   |
| Host | Spark | Spark Worker WEB UI | public | 8084 | WEB UI, The default port is 8081. However, 8084 is set because 8081 to 8083 were occupied by others. |
| Host | Spark | Spark Application WEB UI | public | 4040, 4041, … | WEB UI, In case multiple application are running on the same host |
| Host | Spark | Spark Driver | public | random |   |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.4 Hadoop

![Hadoop](https://user-images.githubusercontent.com/11935643/163193454-e5e3ec59-0ab4-4525-bdc8-0db09279955c.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | HDFS |	NameNode WEB UI | public | 9870 | WEB UI |
| Host | HDFS | DataNode WEB UI | public | 9864 | WEB UI |
| Host | HDFS | NameNode | public | 9000 |   |	
| Host | HDFS | DataNode for Data Transfer | public | 9866 |   |	
| Host | HDFS | DataNode for IPC | public | 9867 |   |	
| Host | HDFS | Secondary NameNode WEB UI | public | 9868 | WEB UI |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.5 Cassandra

![Cassandra](https://user-images.githubusercontent.com/11935643/156877883-49d5f8d0-adf2-45b2-a038-172c4339aa90.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Host | Cassandra | Cassandra | public | 9042 |   |
| Host | Cassandra | Cassandra Storage | local | 7000 |   |
| Host | Cassandra | JMX | local | 7199 |   |
| Host | Cassandra | JMX | local | random |   |	

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.6 ELK (Elasticsearch, Logstash & Kibana)

![ELK](https://user-images.githubusercontent.com/11935643/163314285-5c9dde0a-dc80-451e-aa10-b0d87af6f6da.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| Docker | Elasticsearch | REST API | public | 9200 | REST API |	
| Docker | Elasticsearch | Node | public | 9300 |     |
| Docker | Logstash | REST API | public | 9600 | REST API |
| Docker | Logstash | TCP Input | public | 5000 |     |
| Docker | Logstash | Beats Input | public | 5044 |     |
| Docker | Kibana | Kibana | public | 5601 | WEB UI |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

## 2.7 Zabbix

![Zabbix](https://user-images.githubusercontent.com/11935643/163511925-3fc882df-ac92-4995-b869-d5a4f993f318.png)

| Domain | Product | Service | Range | Port | Remarks |
| --- | --- | --- | --- | --- | --- |
| HOST | Zabbix | Agent | public | 10050 |     |
| HOST | Zabbix | Server | public | 10051 |     |
| HOST | MariaDB | MariaDB | local | 3306 |     |
| HOST | Apache HTTP | HTTP | public | 80 | WEB UI |

Range: public = external publishing, docker = valid only within Docker, local = valid only on localhost

[>> Back to HOME](https://github.com/mata-elang-stable/developersguide/wiki/)