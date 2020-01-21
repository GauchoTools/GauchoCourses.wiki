This page explains how to build and run the application on your local machine.

## Prerequisites

Install the following development tools. Links are provided with instructions for Mac, Linux, and Windows. These tools are required to build and run the application locally.

- Java 8 (via OpenJDK8)
  - [Windows]()
  - [Mac]()
  - [Linux]()
- Maven 3
  - [Windows]()
  - [Mac]()
  - [Linux]()
- npm (version 6.12.0)
  - [Windows]()
  - [Mac]()
  - [Linux]()

## Development Tools

We suggest using [VS Code]() and [IntelliJ](https://www.jetbrains.com/idea/download/). The project is configured to work with VS Code's debugging and execution tools. All these editors are free.

TODO: Do we still need to add the note for `-compile` flag on IntelliJ?

### Other Tools

Finally, install the [GitHub Desktop](https://desktop.github.com/) GUI for interacting with Git. This will help you switch between branches, create Pull Requests, and push commits. (Don't be a hero, you don't have to use the Git command line.)

## Cloning the project

## Run the app

Once the project is on your local machine, use Maven and the Spring Boot plugin to build and run the application.

```shell
cd GauchoCourses 
mvn spring-boot:run
```

The application will start running on port `8088`. Open a browser to `127.0.0.1:8088`. 

Congratulations, the project is running and you are ready to start contributing!

## Next Steps

- See the Local Development Workflow page for tips on how to work more productively with Vue and Spring Boot
- Check out the Contributing Guide to learn how to contribute to GauchoCourses