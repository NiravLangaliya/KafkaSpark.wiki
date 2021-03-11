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


create(t:Table {name:'consumer',key:'', is_view:false}) return t;

match(b:Table), (t:Table) where b.key='' and t.key='' create (b)-[r1:UPSTREAM]->(t)-[r2:DOWNSTREAM]->(b) return b,t


MATCH (down_parent:Table)<-[downstream_len:DOWNSTREAM*..3]-(child:Table {key:''})-[upstream_len:UPSTREAM*..1]->(up_parent:Table)
RETURN {node:child,upstream_entities:collect(distinct{level:LENGTH(upstream_len),key:up_parent.key}),downstream_entities:collect(distinct{level:LENGTH(downstream_len),key:down_parent.key})}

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


```
export FLASK_APP_MODULE_NAME=flaskoidc`
`export FLASK_APP_CLASS_NAME=FlaskOIDC`
`export FRONTEND_SVC_CONFIG_MODULE_CLASS='amundsen_application.oidc_config.OidcConfig'`
`export APP_WRAPPER=flaskoidc`
`export APP_WRAPPER_CLASS=FlaskOIDC`
`export SQLALCHEMY_DATABASE_URI='sqlite:///sessions.db'`
`export SESSION_TYPE='sqlite:///sessions.db'`
`export FLASK_OIDC_SECRET_KEY='base-flask-oidc-secret-key'`
`# Comma separated string of URLs which should be exposed without authentication, else all request will be authenticated.`
`export FLASK_OIDC_WHITELISTED_ENDPOINTS="status,healthcheck,health"`
`export FLASK_OIDC_LOG_DATE_FORMAT='%Y-%m-%dT%H:%M:%S%z'`
`export FLASK_OIDC_LOG_LEVEL='INFO'`
`export OIDC_CLIENT_SECRETS='./client_secrets.json'`
`export OVERWRITE_REDIRECT_URI=False`
`export OIDC_CALLBACK_ROUTE='/oidc_callback'`
`and also added get_access_headers and get_auth_`
```

https://docs.google.com/document/d/1FPa9AK_ILINL399ykm-X6e6EOqXQ7bvgbevV3Ip-K-U/edit#heading=h.pk0xn3o67x63