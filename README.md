
# AWS Spring Boot Cloud Application

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Project Overview

This project focuses on Apache Maven build automation and Spring Boot application deployment on AWS.

The objective is to practice Java application builds, dependency management, JAR packaging, continuous integration and three-tier cloud architecture.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Amazon RDS MySQL
- Java
- Apache Maven
- Spring Boot
- Python Streamlit
- GitHub Actions
- Linux
- Git & GitHub

## Application Architecture

```mermaid
flowchart LR
    A[User] --> B[EC2 - Streamlit Frontend]
    B --> C[EC2 - Spring Boot Backend]
    C --> D[(Amazon RDS MySQL)]
```

## Deployment Workflow

1. Configure the Amazon RDS MySQL database.
2. Launch frontend and backend EC2 instances.
3. Install Java and Apache Maven.
4. Configure application environment variables.
5. Build and package the Spring Boot application.
6. Run the backend application.
7. Configure the Streamlit frontend.
8. Verify application and database connectivity.

## Maven Commands

```bash
mvn --version
mvn validate
mvn compile
mvn test
mvn clean package
mvn clean verify
```

## Continuous Integration

GitHub Actions is used to practice automated Maven builds.

The build-only CI workflow includes:

- Source code checkout
- Java 17 environment setup
- Maven dependency management
- Project validation
- Compilation and testing

## Repository Scope

This repository contains Maven practice configuration and deployment documentation. The complete student management application requires separate frontend and backend source files.

## Learning Objectives

- Maven build lifecycle
- Java dependency management
- JAR file packaging
- AWS three-tier architecture
- EC2 application hosting
- RDS database integration
- CI automation using GitHub Actions

## Security

- Store credentials securely.
- Restrict access using AWS security groups.
- Avoid committing sensitive information.
- Remove unused AWS resources to avoid charges.

## Acknowledgement

Based on instructor-provided learning materials for Maven, Spring Boot and AWS deployment practice.

---

**AWS Cloud | DevOps | Maven | CI Automation**
