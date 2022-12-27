If you only want to build the Gale .jar file yourself, without a plan to add or change any patches, you can build Gale by following these steps.

<table><tr><td>ℹ️ This tutorial is written for <a href="https://github.com/GaleMC/Gale">Gale</a>, but you can follow the same steps on any other fork!</td></tr></table>

## Preliminaries

- You need to know how to open a command terminal and run commands
- You will need 6+ GB of free RAM
- You must have installed Java JDK 17 or higher
- You must have installed Git (or a Git client like GitHub Desktop, Sourcetree or IntelliJ IDEA).\
  You don't need to know how to use Git.

- *(Windows only)* On Windows: you should install WSL:
    - Open PowerShell and type `wsl --install`
    - Install Java JDK 17 *on WSL*
    - Do everything in this tutorial on WSL

  (You can also just do everything on Windows, without using WSL, but it will be much much slower!)

## 1. Clone Gale to your machine

First, you must clone the repository onto your own machine. There are two ways to do this:
- with the `git init` command, or
- with a Git client (for example GitHub Desktop, Sourcetree or IntelliJ IDEA)

### With `git init`

- Open a command terminal
- Go to the directory in which you would like to place the Gale directory.\
  (A new directory called 'Gale' will be created: for example, if you go to `~/minecraft_stuff`, the Gale files will be placed in `~/minecraft_stuff/Gale`)
- Run the following command: `git init https://github.com/GaleMC/Gale.git`

### With GitHub Desktop

- **File** > **Clone repository...** > **URL**
- Paste the following URL: `https://github.com/GaleMC/Gale.git`
- *Optional*: choose a folder to place Gale in\
  (you can skip this to use the default location)
- **Clone**

### With Sourcetree

- **File** > **Clone / New...**
- In the *Source Path / URL* field, paste the following URL: `https://github.com/GaleMC/Gale.git`
- *Optional*: choose the folder to place Gale in\
  (you can skip this to use the default location)
- **Clone**

### With IntelliJ IDEA

- **File** > **New** > **Project from Version Control...**
- In the *URL* field, paste the following URL: `https://github.com/GaleMC/Gale.git`
- *Optional*: choose the folder to place Gale in\
  (you can skip this to use the default location)
- **Clone**
