If you only want to build the server .jar file yourself, without a plan to add or change any patches, you can follow these steps.

<table><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;ℹ️&nbsp;&nbsp; This tutorial is written for <a href="https://github.com/GaleMC/Gale">Gale</a>,
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but you can follow the same steps on any other fork!&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

<table><tr><td>
<br>
&nbsp;&nbsp;&nbsp;ℹ️&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td>
<td>
This tutorial is written for <a href="https://github.com/GaleMC/Gale">Gale</a>,
<br>
but you can follow the same steps on any other fork!
</td></tr></table>

<table><tr><td align="center">
<br>
&nbsp;&nbsp;&nbsp;ℹ️&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td>
<td>
&nbsp;&nbsp;&nbsp;This tutorial is written for <a href="https://github.com/GaleMC/Gale">Gale</a>,&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;but you can follow the same steps on any other fork!&nbsp;&nbsp;&nbsp;
</td></tr></table>

## Requirements beforehand

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You need to know how to open a command terminal and run commands

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You will need 6+ GB of free RAM

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You must have installed Java JDK 17 or higher

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You must have installed Git (or a Git client like GitHub Desktop, Sourcetree or IntelliJ IDEA).\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;You don't need to know how to use Git.

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; *(Windows only)* On Windows: you should install WSL:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp; Open PowerShell and type `wsl --install`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp; Open a wsl command line (type `wsl` into Start and press Enter)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp;Install Java JDK 17 on WSL by running this command in the WSL command window:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `sudo apt-get update && sudo apt-get upgrade && sudo apt install openjdk-17-jdk openjdk-17-jre`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp; Do everything in this tutorial on WSL

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(You can also just do everything on Windows itself, without using WSL, but it will be much much slower!)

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

## 2. Create the Paperclip jar file

- In a command terminal, navigate to the `Gale` folder you just created\
  (if you type `ls` and you see a file called `.editorconfig` and a file called `gradlew`, you are in the right folder)

- Run the following command: `./gradlew applyPatches`
  <table><tr><td>
  <br>
  &nbsp;&nbsp;&nbsp;&nbsp;⚠️&nbsp;&nbsp; This step needs a lot of memory!&nbsp;&nbsp;&nbsp;&nbsp;
  <br><br>
  <blockquote>
  For some systems, you need at least 6+ GB of free RAM, but on other systems, you need at least 10+ GB of free RAM!
  <br>
  If you do not have enough memory, you will get a very vague  error saying the task failed, without an explanation.
  </blockquote>
  </td></tr></table>

- Run the following command: `./gradlew createReobfPaperclipJar`

- You will find the .jar file in: `.../Gale/build/libs/`\
  For 1.19.3, it is called `gale-paperclip-1.19.3-R0.1-SNAPSHOT-reobf.jar`

- You can place the .jar file in the place of the normal vanilla or Paper jar, and run it!