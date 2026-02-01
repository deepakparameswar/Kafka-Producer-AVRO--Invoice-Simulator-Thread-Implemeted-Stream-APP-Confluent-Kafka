## Setup Confluent Kafka before producing
1. Follow the bellow link
    - > https://docs.confluent.io/platform/current/get-started/platform-quickstart.html
2. Follow the Scripts to create the topics with specified `partitions` and all in side the `confluent kafka`
3. Also make sure the simulator app is up and running
    - > GIT URL:  https://github.com/deepakparameswar/Kafka-Producer-AVRO--Invoice-Simulator-Thread-Implemeted-Confluent-Kafka.git
4. CURL to check the schema details
   - > curl -X GET http://localhost:8081/subjects/pos-value/versions/latest