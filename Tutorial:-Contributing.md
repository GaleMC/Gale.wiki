This tutorial quickly shows you how to set up a fork of Gale so that you can make a pull request that modifies existing patches or adds new patches.

<table><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;ℹ️&nbsp;&nbsp;&nbsp; This tutorial is written for <a href="https://github.com/GaleMC/Gale" target="_blank">Gale</a>,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; but you can follow the same steps on any other fork!&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

## Requirements beforehand

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You need to know how to open a command terminal and run commands

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You need to know how to use Git.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If you don't know Git, check out a tutorial online (for example [this one](https://www.youtube.com/watch?v=tRZGeaHPoaw)).\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Specifically, you should know how to do an *interactive rebase* in Git: `git rebase -i`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; (Check out [this video](https://www.youtube.com/watch?v=zb5TXz2dHbU), for example)

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You will need 6+ GB of free RAM

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You must have installed Java JDK 17 or higher

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You must have installed [IntelliJ IDEA](https://www.jetbrains.com/idea/)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Other IDEs are much harder to use for this project)

<!--&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; You must have installed Git (or a Git client like GitHub Desktop, Sourcetree or IntelliJ IDEA)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This tutorial will use [IntelliJ IDEA](https://www.jetbrains.com/idea/)-->

&nbsp;&nbsp;&nbsp;&nbsp;✔&nbsp; *(Windows only)* On Windows: you should install WSL:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp; Open PowerShell and type `wsl --install`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp; Open a wsl command line (type `wsl` into Start and press Enter)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp;Install Java JDK 17 on WSL by running this command in the WSL command window:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `sudo apt-get update && sudo apt-get upgrade && sudo apt install openjdk-17-jdk openjdk-17-jre`\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;●&nbsp;&nbsp; Do everything in this tutorial on WSL

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(It is *possible* without WSL, but 100 things can go wrong, so I don't recommend it)

## 1. Fork the project

Setting up the project is not a one-click step, but it's pretty easy.

### 1.1. Create a fork of the GitHub project

- Click **Fork** in the top-right corner of the Gale project page
  
  ![Click "Fork" in the top-right corner of the Gale project page](https://i.imgur.com/SzG6q3F.png)

- Click **Create a new fork**
  
  ![Click "Create a new fork" from the dropdown menu](https://i.imgur.com/aDIZB1v.png)

- Click **Create fork**
  
  ![Click "Create fork"](https://i.imgur.com/a4OL4f0.png)
  
  You will now be on the repository page for your own fork of Gale,\
  (for example: on `https://github.com/<username>/Gale`)

### 1.2. Clone the repository to your machine

- 
  On your own fork's page, click the green **Code** button
  
  TODO IMAGE

- Copy the URL shown\
  (which will be something like `https://github.com/<username>/Gale`)
  
  TODO IMAGE

- Open a command terminal

- Go to the directory in which you would like to place the Gale directory.\
  (A new directory called 'Gale' will be created: for example, if you go to `~/minecraft_stuff`, the Gale files will be placed in `~/minecraft_stuff/Gale`)

- Run the following command with the URL you copied earlier: `git clone <url>`\
  (for example, I would do `git clone https://github.com/MartijnMuijsers/Gale.git`)
  
  The Gale project will be cloned into the 'Gale' folder.

## 2. Learn how Paperweight works

Now, if you don't know how Paperweight works yet, read through <a href="" target="_blank">this simple explanation</a>. Then, continue with the next step.

## 3. Get the code working

## 4. Brand your fork