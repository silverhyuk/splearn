# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Spring Boot learning project (`splearn`) built with Java 21 and Gradle. It's a basic Spring Boot web application with JPA data access, using MySQL for production and H2 for development/testing.

## Prerequisites

- Java 21+ (project uses Java 21 toolchain)
- SDK environment configured with Java 21 via `sdk env init`

## Development Commands

**Build and Run:**
- `./gradlew build` - Build the project
- `./gradlew bootRun` - Run the Spring Boot application
- `./gradlew test` - Run all tests
- `./gradlew clean` - Clean build artifacts

**Docker:**
- `docker compose up` - Start MySQL database (port 3307)
- Database: `splearn`, User: `spring`, Password: `secret`

## Architecture

**Package Structure:**
- `davidspring.splearn` - Root package
- Standard Spring Boot Maven/Gradle project layout

**Key Dependencies:**
- Spring Boot 3.5.3
- Spring Data JPA
- Spring Web
- Lombok for boilerplate reduction
- H2 (development) and MySQL (production) databases
- Docker Compose support for local MySQL

**Database Configuration:**
- Application connects to MySQL via Docker Compose
- H2 available as runtime dependency for testing
- MySQL runs on port 3307 (mapped from 3306)

## Testing

- Uses JUnit 5 Platform
- Basic Spring Boot test setup with `@SpringBootTest`
- Run single test: `./gradlew test --tests ClassName`