# THIS PAGE WAS COPIED FROM THE PREVIOUS REPO AND IS OUT OF DATE!





# Getting started

This page explains how to get your computer set up for the project. You will install some tools, then build and run the application on your local machine.

## Prerequisites

Install the following development tools. Links are provided with instructions for Mac, Linux, and Windows. These tools are required to build and run the application locally.

- [Node and npm ](https://nodejs.org/en/). The application was written with Node 12
- [Java 8](https://adoptium.net/temurin/releases?version=8) (There's an OS selector on the left/)
- [Maven 3](https://mkyong.com/maven/install-maven-on-mac-osx/)
- [Git](https://help.github.com/en/github/getting-started-with-github/set-up-git)
- [GitHub Desktop](https://desktop.github.com/) Optional but highly recommended

## Development Tools

We suggest using [VS Code](https://code.visualstudio.com/download) for frontend development and [IntelliJ](https://www.jetbrains.com/idea/download/) for the backend. The project is already configured to work with VS Code's debugging and execution tools. Both editors are free.

### Suggested VS Code Plugins

- [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
- [Maven for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven)
- [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)

### Other Tools

- [Vue.js DevTools for Chrome](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en)
- [GitHub Desktop](https://desktop.github.com/) is a GUI for interacting with Git. This will help you switch between branches, create Pull Requests, and push commits. (Don't be a hero, you don't have to use the Git command line.)
- [Postman](https://www.postman.com/) great for testing API responses (remotely or locally)

## Clone the project

Click the "Clone" button on the the [project site](https://github.com/GauchoTools/GauchoCourses/). This will create a copy of the project under your account.

Clone the project locally using `git clone https://github.com/<YOUR-ACCOUNT>/GauchoCourses`

## Install dependencies

Once the project is on your local machine, use Maven and the Spring Boot plugin to build and run the application.

```shell
cd GauchoCourses/frontend
npm run dev
```

Congratulations, the project is running and you are ready to start contributing! If these steps did not work, please open an issue.

## Next Steps

- Go to the [Development Workflow](https://github.com/JasonFreeberg/GauchoCourses/wiki/development-workflow) page 