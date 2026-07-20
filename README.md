# hello-world

**Module:** Maven SE Lab - Hello World

**Student:** WWAST Fernando

**Registration Number:** 244063P

## Task Summary

### Task 1: Create the Maven project
The first task was to create a Java project using Maven. This set up the standard Maven directory structure, project metadata, and build configuration for the application.

### Task 2: Add the JColor dependency and colorize the output
The second task was to add the `JColor` dependency to the Maven project and update the application output to use colored text. The `App` class now prints "Hello World!" in different styles and colors using JColor.

## Build and Run Instructions

### Create the project
The project was initially created using the Maven quickstart archetype:

```bash
mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=hello-world -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.4
```

### Build the project
Run the following command from the root of the repository:

```bash
mvn clean package
```

### Run the application
After packaging, run the generated shaded JAR from the `target` directory:

```bash
java -jar target/hello-world-1.0-SNAPSHOT.jar
```

### Run the tests
To execute the test suite, use:

```bash
mvn test
```
