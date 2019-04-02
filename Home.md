# Spring Boot Rest API using Hibernate

POST		/api/employees		Create a new employees

GET		/api/employees		Get a list of employees

GET		/api/employee/{id}	Get a single employee

PUT		/api/employee		Update an existing employee

DELETE		/api/employee/{id}	delete an existing employee


**Development process:**

Update db config in application.properties file
Create Employee Entity
Crete Service interface
Create Service implementation
Create DAO interface
Create DAO implementation
Create Rest Controller to use service
