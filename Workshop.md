## Required knowledge

* Java 8
* Basics of using Spring Boot
* Java IDE installed
* access to maven repository (internet access)
* Gradle knowledge is useful (but we can stick with Maven)

## Teams

* Everyone finds a pair, or group of 3 people
* We will be doing development in pairs or small teams, making sure that we switch keyboard every 20 minutes.

## Set up Heroku & Spring Boot

Follow [Deploying Spring Boot Apps To Heroku](https://devcenter.heroku.com/articles/deploying-spring-boot-apps-to-heroku) - make sure you can deploy app to spring boot.
- skip Connecting to a database chapter, and all till the end. We mainly care about spring boot app being deployed successfully to heroku

## Starting - dividing teams into three groups

* Team A - builds service which will accept XML Trade (simplified, see below) via REST API. It should process it to JSON, and send to the Team B service. Additionally, it should expose client app (UI or console), which will upload chosen XML message
```
<trade>
<symbol>UBS</symbol>
</trade>
```

* Team B - it consumes json message from previous service - then it enriches it with additional parameters from [Markit on demand](http://dev.markitondemand.com/MODApis/) - it should download company name and exchange using Company Lookup API. Finally, it should extend received json message with company name and exchange and send it to the final destination - service build by Team C

* Team C - it builds destination service, which will be storing messages via REST API to the file, and allowing to query for a data through other Rest API endpoints