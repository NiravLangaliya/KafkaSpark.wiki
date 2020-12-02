Welcome to the KafkaSpark wiki!

**<u>Start Kafka Connector</u>**

```
curl -X POST http://localhost:8083/connectors -H "Content-Type: application/json" -d '{
      "name": "jdbc_source_mysql_01",
      "config": {
              "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
              "connection.url": "jdbc:mysql://localhost:3306/demo",
              "connection.user": "",
              "connection.password": "",
              "topic.prefix": "mysql-01-",
              "poll.interval.ms" : 3600000,
              "mode":"bulk"
              }
      }'
```

    create(b:Badge {key:'pii', category:'table_status'}) return b

    match(b:Badge), (t:Table) where b.key='pii' and t.key='mysql://def.demo/emp' create (b)-[r1:BADGE_FOR]->(t)-[r2:HAS_BADGE]->(b) return b,t

    match(b:Badge), (t:Column) where b.key='pii' and t.key='mysql://def.demo/emp/ename' create (b)-[r1:BADGE_FOR]->(t)-[r2:HAS_BADGE]->(b) return b,t

https://eugeneyan.com/writing/data-discovery-platforms/#questions-we-ask-in-the-data-discovery-process

https://docs.databricks.com/spark/latest/structured-streaming/avro-dataframe.html



![List_bulk_load_topics](https://github.com/NiravLangaliya/KafkaSpark/blob/main/List_bulk_load_topics.png)


**JAR Files:** 

```
org.apache.spark:spark-sql-kafka-0-10_2.12:3.0.1
io.delta:delta-core_2.12:0.7.0
mysql-connector-java-5.1.48.jar
mysql-connector-java-5.1.48-bin.jar
pyspark --class "org.myspark.KafkaStream" --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.0.1,io.delta:delta-core_2.12:0.7.0
```

