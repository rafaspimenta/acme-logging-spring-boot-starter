# Acme Logging Spring Boot Starter

Starter module for the Acme Logging library that provides a convenient way to add auto-configuration support to Spring Boot applications.

## Project Structure

This project is part of the Acme Logging starter architecture:

- **acme-logging** - Core library containing `AcmeLogger` and `LogLevel` classes
  - GitHub repo: https://github.com/rafaspimenta/acme-logging
- **acme-logging-spring-boot-autoconfigure** - Auto-configuration module that configures `AcmeLogger` beans
  - GitHub repo: https://github.com/rafaspimenta/acme-logging-spring-boot-autoconfigure
- **acme-logging-spring-boot-starter** - Starter module (this project)
  - GitHub repo: https://github.com/rafaspimenta/acme-logging-spring-boot-starter

## Overview

This starter is a "thin jar" that aggregates dependencies, making it easy to add Acme Logging to your Spring Boot application. It automatically brings in:

- The auto-configuration module
- The core library (`AcmeLogger` and `LogLevel` classes)

## Usage

Add the starter dependency to your Spring Boot application:

```xml
<dependency>
    <groupId>com.pimenta</groupId>
    <artifactId>acme-logging-spring-boot-starter</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

The `AcmeLogger` bean will be automatically configured and available for injection.

## Configuration

Configure via `application.properties` or `application.yml`:

```properties
acme.logging.enabled=true
acme.logging.level=INFO
```

**Supported log levels**: `DEBUG`, `INFO` (default), `WARN`, `ERROR`

## Injecting the Logger

Once configured, inject `AcmeLogger` into your components:

```java
@Service
public class MyService {
    private final AcmeLogger logger;
    
    public MyService(AcmeLogger logger) {
        this.logger = logger;
    }
    
    public void doSomething() {
        logger.info("Processing request...");
    }
}
```

## Requirements

- Java 25+
- Spring Boot 4.0.0+

