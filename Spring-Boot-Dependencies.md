# Spring Boot Dependencies 

## What are Dependencies?
* External libraries/modules required for your Spring Boot application.
* Managed using Maven or Gradle.
* In a Maven project, dependencies live inside `pom.xml`.

## pom.xml Overview
* `pom.xml` controls:
  * Project metadata (group, artifact, name, version)
  * Dependency list
  * Build configuration
* Dependencies are placed inside:
  `<dependencies> ... </dependencies>`

## Starter Dependencies
* Spring Boot provides **starter** dependencies (pre-packaged, curated sets).
* Example:
  * `spring-boot-starter-web` = everything required for a web application (Spring MVC, REST, Tomcat, JSON).
* Benefits:
  * No need to manually add dozens of libraries.
  * Reduces boilerplate and configuration effort.

## Third-Party Dependencies
* You can add non-Spring dependencies such as:
  * Database drivers (MySQL, PostgreSQL, Oracle)
  * NoSQL connectors (MongoDB, Redis)
  * Caching libraries
  * Other frameworks or utilities
* Simply add their `<dependency>` block inside `pom.xml`.

## Searching for Dependencies (Maven Central)
* Visit: **https://search.maven.org**
* Official repository for all Maven packages.
* Steps:
  1. Search for any dependency (example: Spring Boot DevTools).
  2. Click the result.
  3. Copy the dependency block.
  4. Paste inside `<dependencies>` in `pom.xml`.
* You can also switch view to Gradle if needed.

## Version Selection
* Maven Central shows:
  * Latest version
  * Release date
  * License information
* You can browse older versions when needed.

## Differences Between Spring Initializr vs Maven Central
* **Spring Initializr includes only:**
  * Popular
  * Stable
  * Commonly used Spring Boot dependencies.
* It *does not* include:
  * Niche libraries
  * Less-known or custom tools
  * Unstable or non-LTS versions
* If something is missing:
  * Get it from Maven Central
  * Or from the library provider's official site

## Why a Dependency Might Not Be in Spring Initializr
* It’s new or not widely used.
* It’s niche or custom.
* Its version is not yet considered stable.
* Spring Initializr is curated by the Spring team + community feedback.

## Example Dependency Block

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

## How IntelliJ Fetches Dependencies
* After adding a dependency in `pom.xml`, IntelliJ:
  * Detects changes
  * Downloads required libraries automatically
* They appear under **External Libraries** in the project.

