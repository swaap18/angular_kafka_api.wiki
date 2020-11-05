Welcome to the angular_kafka_api:

Downloading kafka to local:
1. https://kafka.apache.org/downloads
2. unzip folder and navigate to C:\Development_Avecto\kafka\bin\windows . Start three command prompts from here
        1. zookeeper-server-start.bat  config/zookeper.properties
        2.kafka-server-start.bat config/server.properties
        3.Create topic  (if doesnot exist) :
       kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic       <topic name>
        4.kafka-console-producer.bat --broker-list localhost:9092 --topic test

       **JavaApi SpringBoot API**
       •	Consumer.java: Kafka listener which listens to input provided by producer 
       •	Simple Message Template : uses websocket to send data to UI subscribed to port:9000
       •	WebSocketConfig.java: configures endpoint and allows request from http://localhost:4200 only

       **UI   Angular**
       •	WebsocketApi.ts: uses Stomp client to subscribe to socket created and listens to message send through backend. It emits value to 
                app.component.ts
       •	Appcomponent.ts: subscribes to value emitted by WebsocketApi.ts and binds data to text field of ClientId and LoanNumber. As soon as 
                text field gets it value a filter operation is performed to populate data based on respective inputs.
       •	Appcomponent.html: UI screen which prints values after filter operation



