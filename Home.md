# Spring Boot Rest API using Hibernate

* POST		/api/employees		Create a new employees
* GET		/api/employees		Get a list of employees
* GET		/api/employee/{id}	Get a single employee
* PUT		/api/employee		Update an existing employee
* DELETE		/api/employee/{id}	delete an existing employee


**Development process:**

1. Update db config in application.properties file
2. Create Employee Entity
3. Crete Service interface
4. Create Service implementation
5. Create DAO interface
6. Create DAO implementation
7. Create Rest Controller to use service

## Spring Boot Starter
* spring-boot-starter-data-jpa
* spring-boot-starter-web
* spring-boot-devtools
* h2

**h2-console URL**

http://localhost:8000/h2-console


## Auto Data Source Configuration

* Based on configs, spring boot automatically create the beans:
  DataSource, EntityManager, ...
* You can inject these into your app, example DAO class
* EntityManager is from Java Persistance API (JPA)

* In Spring Boot, Hibernate is the default implementation of JPA
* EntityManager is similar to Hibernate SessionFectory
* EntityManager can serve as a wrapper for Hibernate Session object.
* We can inject the EntityManager into our DAO.

## JDBC Connection in Application.properties

* spring.datasource.url=jdbc:h2:~/employeedb
* spring.datasource.username=sa
* spring.datasource.password=

## Spring Boot Common application-properties

https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html

**How to send Post Request using Postman**

1. Select method type POST
2. enter URL : http://localhost:8080/api/employees
3. Select Body
4. Select Raw and JSON(Application/Json)
5. Enter below JSON

{

    "firstName": "Manish",

    "lastName": "Jain@luv2code.com",

    "email": "Jain"

}



