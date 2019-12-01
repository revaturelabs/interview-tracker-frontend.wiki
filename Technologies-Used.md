

## Ng Calendars

Imports a calendar feature. When scheduling an interview, we can select a date. Also, we use the ng calendar feature when selecting a start and end date for our cohorts.
## Ng Http Loader

The Ng Http Loader provides an HTTP Interceptor and some spinner components. This is used in our application whenever data is being loaded and there is a load bar animation on the screen.
## Angular 8

Front end was built on the Angular framework. We used HTML, SCSS, and Typescript. Our styling was achieved with Angular material on SCSS. Our DOM was composed with Typescript and we were able to display our data with HTML. With Angular we had separate components, all of them played a key role in the functionality of the application. We were able to connect and transition around our code using routing, allowing us to navigate through our components smoothly.

## Spring Framework

The middle end of our application was done in Spring Boot. The application that was handed to us already included Spring Boot and so we didn't touch this side as much. But what Spring allowed us to achieve was enabling our microservice components as well as add any business logic. Whenever we have a client request to receive any information that is stored in the database, Spring was the physical connection to both. Our methods within Spring handled the requests and sent it off to our database to retrieve the information.
## Postgres

We used Postgres in order to manipulate our database. Using CRUD methods, we were able to create, store information, alter existing information and also delete if needed. We were able to manipulate of our data using scripts. Our database holds the data we store from interviews, jobs, and possible candidates.
## Postman

We used Postman in order to test all of our endpoints. It allowed us to verify that the services on the middle end were  working as intended. Postman was an easy way to tell if we were getting any status code errors without opening up the actual application.
## JUnit

JUnit was used throughout our middle end logic. Several methods were tested using JUnit which would simply return a green color for success or a red for failure. If the color red is returned then we are given detail as to what method went wrong and how many failures we got.
## Karma Jasmine

Karma Jasmine was our technology for testing the Front end. Once ran, a browser pop-up displays each unit test written. The tests were built in the .spec.ts file for each corresponding components. 