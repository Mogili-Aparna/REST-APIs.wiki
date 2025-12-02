# application.properties

## What is application.properties?
* A configuration file under `src/main/resources/`
* Allows you to **customize Spring Boot’s default behavior**
* You configure the application using **key–value pairs**
* Alternative format: `application.yml` (YAML), but we use `.properties`

---

## Where to find official property list?
* Search: “application properties spring boot”
* First result: Spring Boot Official Documentation 
* https://docs.spring.io/spring-boot/appendix/application-properties/index.html (link changes everytime, so search is better)
* Contains:
  * Full list of supported properties
  * Categories: server, datasource, jpa, web, logging, actuator, etc.
* Works for both `.properties` and `.yml`

---

## Example: Changing Server Port
### Default:
* Spring Boot runs on port **8080**.

### To change:
Inside `application.properties`:

```properties
server.port=1990
```

### Steps:
1. Add property → save
2. Restart the application
3. Console logs: “Tomcat started on port 1990”
4. Browser:
   * `localhost:8080` → not reachable
   * `localhost:1990/hello` → works

---

## Configuring a Database (MySQL Example)
Inside `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=admin
spring.jpa.hibernate.ddl-auto=update
```

### Meaning:
* Creates a DataSource pointing to MySQL
* Credentials are supplied
* `ddl-auto=update`:
* Auto updates/creates DB schema whenever entities change

---

## Overriding Properties using Command Line
* Application properties **can be overridden** by CLI arguments
* Example:

```bash
java -jar app.jar --server.port=7070
```

This override takes priority over:

```properties
server.port=1990
```

### Priority order:
1. Command line arguments  
2. application.properties  
3. Default Spring Boot configuration  

---

## Why application.properties is important?
* Allows you to quickly change:
  * Ports  
  * Database settings  
  * Logging levels  
  * Profiles  
  * Multipart settings  
  * Web behavior  
  * JPA/Hibernate config  
  * Mail, Kafka, Redis, Security, etc.
* Enables easy customization **without touching Java code**

---

# Summary
* `application.properties` gives full control over Spring Boot defaults.
* Uses simple `key=value` format.
* Can override server port, DB config, and much more.
* Command line parameters override properties if needed.

