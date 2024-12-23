 ### Ejecutar Zookeeper:

 `./bin/zookeeper-server-start.sh config/zookeeper.properties`

 ### Ejecutar Broker de Kafka:

 `./bin/kafka-server-start.sh config/server.properties`

 ### Crear un topic de Kafka con factor de replicación de 3 y 2 particiones:

 `./bin/kafka-topics.sh--create--bootstrap-server localhost:9092--replication-factor 3--partitions 2--topic testtopic`

 ### Visualizar detalles de un topic de Kafka:

 `./bin/kafka-topics.sh--describe--bootstrap-server localhost:9092 --topic testtopic`
