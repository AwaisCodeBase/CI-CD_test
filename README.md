# Java CI Demo

A simple Java project demonstrating CI/CD with GitHub Actions.

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── java-ci.yml        <-- GitHub Actions workflow
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/example/app/
│   │           └── App.java
│   └── test/
│       └── java/
│           └── com/example/app/
│               └── AppTest.java
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

## Building the Project

### Using Gradle Wrapper (Recommended)

**Unix/Mac:**
```bash
./gradlew build
```

**Windows:**
```bash
gradlew.bat build
```

### Running Tests

**Unix/Mac:**
```bash
./gradlew test
```

**Windows:**
```bash
gradlew.bat test
```

## CI/CD

This project includes a GitHub Actions workflow (`.github/workflows/java-ci.yml`) that:
- Runs on push and pull requests to main/master branches
- Sets up Java 17
- Builds the project using Gradle
- Runs all tests

## Requirements

- Java 17 or higher
- Gradle (or use the included Gradle wrapper)

