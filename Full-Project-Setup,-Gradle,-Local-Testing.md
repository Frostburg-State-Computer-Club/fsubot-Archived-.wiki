# Full Workspace Setup
## Recommended Workspace: IntelliJ Idea

IntelliJ IDEA is an IDE developed by JetBrains which is used in several industry environments and offers a ton of features to make Java programming (and through plugins, any programming) more straightforward and intuitive. For this context, it has out of the box support for gradle/maven etc. The recommended way to get this project is to download IDEA and then simply import the project through git or open the cloned folder. 

IntelliJ Idea Download: https://www.jetbrains.com/idea/download/
(Community edition is free, but if you use your school email you can get a license for the ultimate one for free as well.)

### Import from Version Control
![](https://i.imgur.com/0mQmXrF.png)
Go to File -> New -> Project From Version Control -> Git, then paste in the Github Repo (Clone) Link. 
`https://github.com/Frostburg-State-Computer-Club/fsubot.git`

### Clone Repo and Import into IntelliJ
Clone the repo, then go to File -> New -> Project From Existing Sources, then select the folder you cloned.
`git clone https://github.com/Frostburg-State-Computer-Club/fsubot.git`

## After Importing / Opening the Project
Navigate to any of the .java files in the src directory. At the top of the editor, you may see a banner that says "Project SDK is not defined." Choose the "setup SDK" option on the right hand side and select a valid Java install. For this project, I used 1.8. I'm not sure if future versions will have issues or not.

### Gradle + Syntax Highlighting/Autocomplete Setup
At the bottom of your screen, depending on how you imported, you may see the following message:

![](https://i.imgur.com/lBpo5hv.png)
Click the message, then choose "Import Gradle Project." A window will open up. Mark the box that says "enable auto-imports" and then leave all settings the same. Hit OK.
A build terminal should open, and assuming everything went correctly, you should see a "CONFIGURE SUCCESSFUL" message and then changes to the project structure. You should have syntax highlighting in the project now. 

If at any point you need to re-import manually or make sure gradle is working, look on the far-right sidebar and choose the "Gradle" sidebar with the blue elephant. Hit the "refresh" icon to reimport the dependencies.

![](https://i.imgur.com/vc68CjN.png)

### Adding External Jar Files (Wolfram Alpha)
(If you're working on Wolfram or need to use a dependency that doesn't have an automatic gradle import option, read this. Otherwise skip it.)
* Inside of your Idea Project, press `(Ctrl+Shift+Alt+S) (Windows)` or `(CMD+Shift+Alt+S) (Mac)`. Linux may vary. This opens the "Project Structure Gui." * On the left side, choose "Modules"
* Double-Click "fsubot" at the bottom of the new menu. 
* On the right hand side, choose the "Dependencies" tab. 
* Press the "+" icon at the far right of the Dependencies menu.
* Choose "Jars or Directories" and then choose your Jar in the selection menu. (Please add the jar to the project in your branch so others can easily get it too, especially if it isn't that big.)
* Attempt to use the Jar in your code and debug as needed.

# Getting your own Bot to Test With #
## Setup ##
1. DOWNLOAD THE DISCORD DESKTOP APP! MAKE AN ACCOUNT! YOUR LIFE WILL BE SO MUCH BETTER! (And it's required.) [https://discord.com/download](https://discord.com/download)
2. Set up the desktop app and make sure you can use it. Create a new Server for you to test. (The app will walk you through it if this is your first time.)
## Create an App ##
3. Head to the Discord Developers page. [https://discord.com/developers/applications](https://discord.com/developers/applications)
4. Create a "New Application." Name it whatever you want (Try to be unique) and ignore the Team Option.
## Create a Bot + Invite it to your Test Server ##
5. Your new Application's page will open. On the left hand side, click the "Bot" sidebar option. Click "Add Bot." Name it.
6. Go to the OAuth2 side tab. In the "scopes" category, choose "bot." A new category will open underneath called "Bot Permissions." For right now, choose "Administrator." Copy the newly generated link in the scopes category, then go to it in your browser.
7. Choose your test server from the dropdown menu and invite the bot. If you check the server, you should now see it present.
## Saving your Token for the TokenLoader ##
8. Head back to the "Bot" tab. Click the "Copy" button under the "Token" field near the top of the page. 
9. In your intelliJ project, right click the "fsubot" folder on the left hand side of the project. Choose New -> File and name it `token.txt` (lowercase!)
10. In the project structure, open token.txt and paste in your token you copied on the first line.

# Testing #
* In a command line or IntelliJ's terminal, checkout your own branch. (You don't have to be on master to test!) `git checkout feat/<Yourbranchname>`
* In the project, open the `src/java/app/Main` file. Add your event listener to the `builder.addEventListeners(` fields if you haven't already. To run the project, click the green play arrow next to `public class Main.` You should see in your IntelliJ terminal the logs start coming up and the bot should come online in your test server. 

# Merging #
Once you're done testing, create a PR on github to get it merged into master. **PLEASE DO NOT COMMIT STRAIGHT TO MASTER.**