This page explains how to get your computer set up for the project. You will install some tools, then build and run the application on your local machine.

## Prerequisites

Install the following development tools. Links are provided with instructions for Mac, Linux, and Windows. These tools are required to build and run the application locally.

- [Node and npm ](https://nodejs.org/en/)
- Java 8 (via OpenJDK8)
  - [Windows](https://adoptopenjdk.net/installation.html#x32_win-jdk)
  - [Mac (using Brew)](https://github.com/AdoptOpenJDK/homebrew-openjdk)
  - [Linux](https://openjdk.java.net/install/)
- [Maven 3](https://www.baeldung.com/install-maven-on-windows-linux-mac)
- [Git](https://help.github.com/en/github/getting-started-with-github/set-up-git)

## Development Tools

We suggest using [VS Code](https://code.visualstudio.com/download) for frontend development and [IntelliJ](https://www.jetbrains.com/idea/download/) for the backend. The project is already configured to work with VS Code's debugging and execution tools. Both editors are free.

TODO: Do we still need to add the note for `-compile` flag on IntelliJ?

### Other Tools

Finally, install the [GitHub Desktop](https://desktop.github.com/) GUI for interacting with Git. This will help you switch between branches, create Pull Requests, and push commits. (Don't be a hero, you don't have to use the Git command line.)

## Fork the project

Click the "Fork" button on the the [project site](https://github.com/GauchoTools/GauchoCourses/). This will create a copy of the project under your account.

Clone the project locally using `git clone https://github.com/<YOUR-ACCOUNT>/GauchoCourses`

## Run the app

Once the project is on your local machine, use Maven and the Spring Boot plugin to build and run the application.

```shell
cd GauchoCourses 
mvn spring-boot:run
```

The application will start running on port `8088`. Open a browser to [http://localhost:8088/](http://localhost:8088/). 

Congratulations, the project is running and you are ready to start contributing! If these steps did not work, please open an issue.

## Next Steps

- See the **Development Workflow** page for tips on how to work more productively with Vue and Spring Boot
- Check out the **Contributing Guide** to learn how to open a pull request