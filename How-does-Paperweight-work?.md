<table align="center"><tr><td>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;🏗️&nbsp;&nbsp;&nbsp; This wiki page is a <b>stub</b>,&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; it is not finished yet&nbsp;&nbsp;&nbsp;&nbsp;
<br>
&nbsp;
</td></tr></table>

I will give an easy explanation of how Paperweight works, and especially how you will use it 99% of the time.

This is useful if you want to make your own Minecraft server implementation fork, or if you want to make pull requests for existing forks, like <a href="https://github.com/GaleMC/Gale" target="_blank">Gale</a>.

## Why use patches?

It is not legal to simply decompile the Minecraft server source code, throw it on a GitHub repository and start editing. So another method to do this was needed. The method the Paper developers decided on is: take the Minecraft server source code, make some modifications, and then only share the modifications on GitHub.

The easiest method to do that is using Git patches. A patch file is just a commit in file form. Normally, Git commits are hidden away in the `.git` folder somewhere where you should not tamper with it. But if you want to share a commit, you can let Git create a patch file for it, and someone else can then turn the patch file into a commit again on their side.

So, in Paper and its forks, the GitHub repository will only contain the patches for the modifications they want to make.

## What does Paperweight do?

Editing patches by hand is not really possible. Paperweight is a piece of software that does the following 3 things for you:
* Automatically download and decompile the upstream project
* Turn your patch files into commits, and after you have edited them, turn your commits into patch files again
* Create a runnable server .jar file that you can give to other

Especially that 2nd one is important, because we can use it to easily edit the Minecraft server source code and save our changes to patch files that we can share.

## Where is what?

In a Paperweight project, you will notice there is a folder called `patches`, usually containing folders named `api` and `server`.\
These patches are the modifications that the project makes to the upstream project.\
In `api` are changes made to the Bukkit API.
In `server` are changes made to the Minecraft server source.

* Automatically download the upstream project\
  (for Paper, the upstream project is Spigot - for Gale, the upstream project is Paper),\
  decompile it if necessary,\
  and write the resulting whole Minecraft server source code to files,
  so we can edit it like any other project in existence.
* Turn the patch files of our fork into commits on top of the upstream server code
* Turn the commits in our fork into patch files
* 