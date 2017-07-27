Welcome to the ApacheKafka wiki!
--------------------------------------
Topic : A stream of messages belonging to a particular category is called a topic

Producer : A producer can be any application that can publish messages to a topic

Consumer : A consumer can be any application that subscribes to topics and consumes 

the messages

Broker : Kafka cluster is a set of servers, each of which is called a broker.



Leader is the node responsible for all reads and writes for the given partition. 

Every partition has one server acting as a leader.

Follower
--------
Node which follows leader instructions are called as follower. If the leader fails, 

one of the follower will automatically become the new leader. A follower acts as 

normal consumer, pulls messages and up-dates its own data store.


"leader" is the node responsible for all reads and writes for the given partition. 

Each node will be the leader for a randomly selected portion of the partitions.
"replicas" is the list of nodes that replicate the log for this partition 

regardless of whether they are the leader or even if they are currently alive.
"isr" is the set of "in-sync" replicas. This is the subset of the replicas list 

that is currently alive and caught-up to the leader.

-----------------------------------------------------

kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 3 --

partitions 1 --topic jsa-replicated-topic

kafka-topics.bat --describe --zookeeper localhost:2181 --topic jsa-replicated-topic

kafka-console-producer.bat --broker-list localhost:9092 --topic jsa-replicated-topic

kafka-console-consumer.bat --bootstrap-server localhost:9092 --from-beginning --

--------------------------------

cluster:3 servers


topic jsa-replicated-topic

