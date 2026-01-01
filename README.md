# SOAP Service with Apache CXF (JAX-WS, JAXB, WSDL, WS-Security)

A comprehensive Java project demonstrating SOAP web services using Apache CXF framework with JAX-WS, JAXB, WSDL generation, and WS-Security implementation.

## Features

- **Code-First Approach**: Define Java interfaces and implementations, let CXF generate WSDL automatically
- **JAX-WS Annotations**: Use Jakarta JAX-WS annotations for service definition
- **JAXB Integration**: Automatic XML/Java object binding (marshalling/unmarshalling)
- **WSDL Generation**: Automatic WSDL contract generation from Java code
- **WS-Security**: Implementation of UsernameToken authentication using WSS4J interceptors
- **Dual Server Modes**: Both secured and unsecured service endpoints
- **Client Demo**: Example client code demonstrating service consumption

## Technologies

- **Apache CXF 4.0.3**: Web services framework
- **Jakarta JAX-WS**: Java API for XML Web Services
- **Jakarta JAXB 3.0.1**: Java Architecture for XML Binding
- **WSS4J 3.0.0**: Apache Web Services Security for Java
- **Java 17**: Programming language
- **Maven**: Build and dependency management
- **Jetty**: Embedded HTTP server

## Project Structure

```
src/main/java/com/acme/cxf/
├── api/
│   └── HelloService.java          # Service interface with JAX-WS annotations
├── impl/
│   └── HelloServiceImpl.java      # Service implementation
├── model/
│   └── Person.java                # JAXB-annotated data model
├── security/
│   └── UTPasswordCallback.java    # WS-Security password callback handler
├── Server.java                    # Unsecured server launcher
├── SecureServer.java              # Secured server with WS-Security
└── client/
    └── ClientDemo.java            # Client demonstration code
```

## Installation

### Prerequisites

- Java 17 or higher
- Maven 3.6 or higher

### Build the Project

```bash
mvn clean install
```

## Usage

### Running the Unsecured Server

```bash
mvn exec:java -Dexec.mainClass="com.acme.cxf.Server"
```

The service will be available at:

- **Endpoint**: `http://localhost:8080/services/hello`
- **WSDL**: `http://localhost:8080/services/hello?wsdl`

### Running the Secured Server

```bash
mvn exec:java -Dexec.mainClass="com.acme.cxf.SecureServer"
```

The secured service will be available at:

- **Endpoint**: `http://localhost:8080/services/hello-secure`
- **WSDL**: `http://localhost:8080/services/hello-secure?wsdl`
- **Credentials**:
  - Username: `student`
  - Password: `secret123`

### Running the Client Demo

First, start one of the servers, then run:

```bash
mvn exec:java -Dexec.mainClass="com.acme.cxf.client.ClientDemo"
```

## Service Operations

### 1. SayHello

- **Operation**: `SayHello`
- **Input**: `name` (String)
- **Output**: `greeting` (String)
- **Description**: Returns a greeting message

### 2. FindPerson

- **Operation**: `FindPerson`
- **Input**: `id` (String)
- **Output**: `person` (Person object)
- **Description**: Finds a person by ID and returns person details

## Key Concepts

### Code-First Approach

This project uses a **code-first** approach where:

- Java interfaces are defined with JAX-WS annotations
- CXF automatically generates the WSDL contract
- The WSDL aligns automatically with the Java interface
- No manual WSDL editing required

### WSDL Elements

- **portType**: Describes operations at the logical level (defined by `@WebService` interface)
- **binding**: Describes protocol and transport details
- **service**: Groups related endpoints
- **message**: Defines data structures for operations

### WS-Security

The secured server implements:

- **UsernameToken**: Authentication using username/password
- **WSS4J Interceptors**: Inbound interceptor validates security headers
- **Password Callback**: Custom handler for credential validation

### JAXB Usage

JAXB is used for:

- **Marshalling**: Converting Java objects to XML
- **Unmarshalling**: Converting XML to Java objects
- Automatic serialization/deserialization in SOAP messages

### Namespace Management

- **targetNamespace**: Defined in `@WebService` annotation
- Provides unique identification for WSDL elements
- Prevents naming collisions
- Used in QName for client service creation

## Generating Client Code from WSDL

To generate client code from a WSDL file:

```bash
wsdl2java -d src/main/java -p com.acme.cxf.client.generated http://localhost:8080/services/hello?wsdl
```

This uses Apache CXF's `wsdl2java` tool to create Java classes from the WSDL contract.

## WSDL Access

Access the WSDL contract by appending `?wsdl` to any service endpoint URL:

- `http://localhost:8080/services/hello?wsdl`
- `http://localhost:8080/services/hello-secure?wsdl`

## Testing

You can test the service using:

- **SoapUI**: Import the WSDL and create test requests
- **Postman**: SOAP request support
- **Java Client**: Use the provided `ClientDemo` class
- **cURL**: Send SOAP requests via command line

## Configuration

### WS-Security Configuration

The secured server uses:

- **Action**: `UsernameToken`
- **Password Type**: `PasswordText` (plain text)
- **Callback Handler**: `UTPasswordCallback` for credential validation

### Service Configuration

- **Service Name**: `HelloService`
- **Port Name**: `HelloServicePort`
- **Namespace**: `http://api.cxf.acme.com/`

## Best Practices

1. **Version WSDL**: Save a copy of generated WSDL in `src/main/resources/wsdl/` to fix the contract consumed by `wsdl2java`
2. **Stable Namespaces**: Use consistent `targetNamespace` values
3. **Operation Names**: Use `@WebMethod(operationName = "...")` to control XML element names
4. **JAXB Annotations**: Properly annotate model classes for correct XML mapping

## Dependencies

Key dependencies include:

- `cxf-rt-frontend-jaxws`: JAX-WS frontend
- `cxf-rt-transports-http-jetty`: HTTP transport with Jetty
- `cxf-rt-ws-security`: WS-Security support
- `jakarta.xml.bind-api`: JAXB API
- `jaxb-runtime`: JAXB implementation
- `wss4j-ws-security-common`: WSS4J security library

## License

This project is provided as an educational example for learning SOAP web services with Apache CXF.
