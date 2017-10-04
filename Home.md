# Building a Kafka based application on Windows
## What this covers:
1. Installation Required (Kafka and Zookeeper)
1. Running the servers
1. Creating a Topic
1. Accessing the Topic from Command Prompt (Sending and Receiving Messages)
1. Creating a Spring boot application for Sending and Receiving Messages
1. Have two consumers listen to the topic
1. Group ID implementation

## Installation Required:
Download Apache Kafka and Zookeeper from [Kafka Installation](https://kafka.apache.org/quickstart)
Set your PATH variable to point to `~\kafka_2.12-0.11.0.1\kafka_2.12-0.11.0.1\bin\windows\`
Starting the Kafka Server
Starting the ZooKeeper Server
Navigate to the Kafka folder
Open 1st command Prompt

    kafka-server-start.bat config\server.properties

Open 2nd Command Prompt
    
    zookeeper-server-start.bat config\zookeeper.properties
## Getting Started:
Create your Topic

    kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic myFirstTopic

Command to list down all your Topics
    
    kafka-topics.bat --describe --zookeeper localhost:2181 --topic my-replicated-topic
    kafka-topics.bat --list --zookeeper localhost:2181

Send Message to Topic
    
     kafka-console-producer.bat --broker-list localhost:9092 --topic myFirstTopic
Open the Window to check the data being produced

     kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic myFirstTopic--from-beginning

Creating a Spring boot application for Sending and Receiving Messages
Use the attached program to 


