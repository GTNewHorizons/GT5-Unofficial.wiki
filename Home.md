Welcome to the GT5-Unofficial wiki!

# Setting up an Intellij development environment

## Requirements
* Oracle JDK 8 - https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* IntelliJ IDEA - https://www.jetbrains.com/idea/download/
* GitKraken - https://www.gitkraken.com/
* MicdoodleCore-Dev-1.7-3.0.12.504.jar - https://www.micdoodle8.com/mods/galacticraft/downloads/dev
* CoFHLib-[1.7.10]1.2.1-185-dev - https://www.curseforge.com/minecraft/mc-mods/cofh-lib/files

## Cloning the repository
1. If you're opening GitKraken for the first time, link it to your github account.
2. Click 'Clone a repo' inside of GitKraken. 
![fig. 1](https://cdn.discordapp.com/attachments/648723216747069441/648723255288659987/git1.png)
3. Copy https://github.com/GTNewHorizons/GT5-Unofficial into the URL box and select a location for the environment.
![fig. 2](https://cdn.discordapp.com/attachments/648723216747069441/648723256093835284/git2.png)
4. Open the repository, if it looks something like this you should be golden.
![fig. 3](https://cdn.discordapp.com/attachments/648723216747069441/648723257666699314/git3.png)
![fig. 4](https://cdn.discordapp.com/attachments/648723216747069441/648723261743562792/git4.png)

## Setting up the IntelliJ IDEA
1. Create a lib folder and copy the MicdoodleCore and CoFHLib into it, the file structure should look like this:
![fig. 5](https://cdn.discordapp.com/attachments/648723216747069441/648732451618816012/idea1.png)
2. Open Intellij, keep the setting default then click 'Open' (using the dracula theme is recommended)
![fig. 6](https://cdn.discordapp.com/attachments/648723216747069441/648732453137285142/idea2.png)
3. Find and select the cloned repository, click ok. Then wait for the loading to fully finish.
![fig. 7](https://cdn.discordapp.com/attachments/648723216747069441/648732455477444608/idea3.png)
4. On the right hand panel, click on Gradle and find runClient under tasks/forgegradle. Right click it then click run.
![fig. 8](https://media.discordapp.net/attachments/648723216747069441/648732459621416970/idea4.png)
5. Once you see the loading screen, you should be ready to make changes to the project.
![fig. 9](https://cdn.discordapp.com/attachments/648723216747069441/648732470866345986/idea5.png)
