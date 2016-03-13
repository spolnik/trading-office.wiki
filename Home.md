# This guide provides information for running Trading Office on your machine

## Before starting
* [Install JDK8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Install git
* [Install RabbitMQ](https://www.rabbitmq.com/download.html)
* [Install Mongodb](https://docs.mongodb.org/manual/administration/install-community/)
* Clone repositories (you can paste it to terminal, it will clone all repo to your current dir):
```
git clone https://github.com/spolnik/trading-office-allocation-message-receiver.git 
git clone https://github.com/spolnik/trading-office-allocation-enricher.git 
git clone https://github.com/spolnik/trading-office-confirmation-sender.git 
git clone https://github.com/spolnik/trading-office-market-data-service.git 
git clone https://github.com/spolnik/trading-office-confirmation-service.git 
git clone https://github.com/spolnik/trading-office-counterparty-service.git 
git clone https://github.com/spolnik/trading-office-eureka-server.git 
git clone https://github.com/spolnik/trading-office.git
```

## Run Eureka Server
* `cd trading-office-eureka-server`
* `./gradlew clean check`
* `./gradlew bootRun`
* you can verify if eureka server works correctly by going to [http://localhost:5000](http://localhost:5000)

## Run Market Data Service

TODO