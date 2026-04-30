# Java Learning Repository

This is a new learning repository for Java, built with Maven and Java 21.

## Getting Started

### Prerequisites

*   Java 21 (OpenJDK)
*   Maven

### Build and Run

To compile the project and run the tests:

```bash
mvn clean test
```

To run the main class (you will need to compile first):

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.learning.Main"
```
