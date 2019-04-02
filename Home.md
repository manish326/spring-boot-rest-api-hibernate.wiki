# Spring Boot Rest API using Hibernate

POST		/api/employees		Create a new employees

GET		/api/employees		Get a list of employees

GET		/api/employee/{id}	Get a single employee

PUT		/api/employee		Update an existing employee

DELETE		/api/employee/{id}	delete an existing employee


**Development process:**

1.Update db config in application.properties file
2.Create Employee Entity
3.Create DAO interface
4.Create DAO implementation
5.Create rest Controller to use DAO
