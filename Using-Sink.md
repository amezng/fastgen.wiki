### What is Sink ?

A Sink is a configurable data storage for the random data set generated. Each **Sink's** configuration is part of its URI. Following are the Sink currently supported.

#### Local File System
 **URI** : `file:/path/to/output/data.out`

#### MongoDB
 **URI** : `mongodb://<hostname>/<database>/<collection>'
 **example** : `mongodb://localhost/randomDB/dataset`

#### RabbitMQ
 **URI** : `rabbit://<hostname>/<virtualhost/<exchange>?user=<username>?password=<password>?routingKey=<routeKey>`
 **example** `rabbit://10.20.30.40/mobile/crashes?user=guest?password=guest?routingKey=event.crashed`
