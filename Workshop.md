# FSU Comp Club Discord Bot with JDA Workshop

## Prerequisites:
1. Git installed on your local machine
2. IDE or Text Editor (IntelliJ recommended, VS Code close second)
3. Github account



# Stage One: Copying the Repo
1. Head over to `#github-usernames` and post your github username there. 
2. Go to [https://github.com/Frostburg-State-Computer-Club/fsubot](https://github.com/Frostburg-State-Computer-Club/fsubot) and clone the repo.
* Click the green “Code” button and then copy the link in the “Clone with HTTPS” section. 
* In a terminal, navigate to place you want to clone the repository to. 
* Run `git clone https://github.com/Frostburg-State-Computer-Club/fsubot.git`
* `cd` into the newly created folder. 
3. Create a new branch for your features.
* The recommended format is `feat/<your-username>`
* The command is `git branch feat/<your-username>`
* Swap to the branch with `git checkout feat/<your-username>`


# Stage Two: Creating your own feature!
1. Brainstorm a feature that you’d like the discord bot to do. This could be simple as a goofy response, a question+answer feature, etc. 
2. In the project structure you’ll see the following layout:

3. Create a new listener class under the “listeners” package. Name it <Feature>Listener. 
4. You should have a file that looks like this:

```java
package listeners;

public class HelloHandler {

}
```

5. Add the following imports to your file:

```java
import net.dv8tion.jda.api.events.message.MessageReceivedEvent;
import net.dv8tion.jda.api.hooks.ListenerAdapter;
```

6. Add the “extends ListenerAdapter” keywords to your class declaration.

```java
public class HelloHandler extends ListenerAdapter {
```
7. Add the following method inside your class.

```java
@Override
public void onMessageReceived(MessageReceivedEvent event) {
   // Cancel this action if the author was the bot,
   // or cancel if the message didn't start with our command character.
   if (event.getAuthor().isBot() || !event.getMessage().getContentRaw().startsWith("$")) {
       return;
   }
   String message = event.getMessage().getContentRaw().substring(1);
   if (message.equals("Hello")) {
       event.getChannel().sendMessage("Hello!").queue();
   }
}
```
* This method is defined in the ListenerAdapter class. Whenever you want your Discord Bot to respond to a message, it needs to “Listen” for it. The onMessageReceived method will fire whenever a new message is heard by the bot, allowing you to code a response. 
The first few lines simply cancel the event if the person who sent the message was another bot or if the message that was sent wasn’t meant for the bot. Most discord bots use something like !command or $command, where the first character tells the bot “hey this command is for you.” In this case, our if statement checks that the message we overheard starts with the trigger “$”.
* In addition, starting at String message... there is an example of a java if statement. The message the user types is saved to the message variable, then using if checks allows you to send messages back. For example, if you wanted to ask the bot how it was and have it say something back, you might add something like this…

```java
if (message.equals("How are you?")) {
   event.getChannel().sendMessage("I'm okay, thanks for asking!").queue();
}
```
8. You should now have a file that looks something like this.

```java
package listeners;

import net.dv8tion.jda.api.events.message.MessageReceivedEvent;
import net.dv8tion.jda.api.hooks.ListenerAdapter;

public class HelloHandler extends ListenerAdapter {
   @Override
   public void onMessageReceived(MessageReceivedEvent event) {
       // Cancel this action if the author was the bot,
       // or cancel if the message didn't start with our command character.
       if (event.getAuthor().isBot() || !event.getMessage().getContentRaw().startsWith("$")) {
           return;
       }
       String message = event.getMessage().getContentRaw();
       if (message.equals("Hello")) {
           event.getChannel().sendMessage("Hello!").queue();
       }
   }
}
```
9. Customize! Make this bot your own. Add cool keyword checks, have it send messages whenever those are made, etc. 


10. When making your if statements, here’s a couple method types you may want to use. 
* Equals
```java
if (message.equals("text")) {
```
The java String .equals() method will check to see if the text provided is the exact same as what the user typed. If your if statement checks for Hello, your bot won’t respond to “hello” in lower case. You can also use something like if (message.toLowerCase().equals(“text”)) { to filter the text down to all lower case first. 
* Contains
```java
if (message.contains("text")) {
```
If you want your bot to send a message more secretly - for example, whenever someone includes the words “hot dog” in their message, you’ll want to use contains. These will make sure that “hot dog” appears anywhere in the bot command. If you want to use this feature, make sure to adjust the top of the onMessageReceived file to look like this instead:

```java
@Override
public void onMessageReceived(MessageReceivedEvent event) {
   // Cancel this action if the author was the bot,
   // or cancel if the message didn't start with our command character.
   if (event.getAuthor().isBot()) {
       return;
   }
   String message = event.getMessage().getContentRaw();
   if(message.contains("This bot sucks")) {
       event.getChannel().sendMessage("I saw that!");
   }
}
```
The bot won’t even start working by default unless it sees the “$” command trigger, so by removing that, the bot will listen to all messages sent and look for (in this case) “This bot sucks”

11. Add, commit, and push your code to your branch on Github.
* Navigate to your project folder
* `git add ./`
* `git commit -m <your cool commit message here>`
* `git push`
* (Then run the command that pops up in your terminal)
12. Ask nicely for your code to be reviewed and merged. 
* Go to [https://github.com/Frostburg-State-Computer-Club/fsubot/pulls](https://github.com/Frostburg-State-Computer-Club/fsubot/pulls) after pushing your code to the repo.
* Click “New Pull Request” on the right hand side.
* Click the “Compare:master” button and choose your branch.
* Submit the request.
* Pray the code linting gods have mercy on your soul.


# Extra Credit: Making your Own Bot

	This project uses the JDA (Java Discord API) library to allow you to access Discord’s API. You can either download the JAR or use Maven/Gradle to get it automatically. For this project, I used Gradle. 

The guide that I based the project on was found here: 

[https://medium.com/discord-bots/making-a-basic-discord-bot-with-java-834949008c2b](https://medium.com/discord-bots/making-a-basic-discord-bot-with-java-834949008c2b)


## Making the Discord-Side Bot
The above guide does not share how to create your own discord app, which is required for the token. You can do that by going to [https://discord.com/developers/applications](https://discord.com/developers/applications) and creating a new application. 

Under the “bots” sidebar, create a new bot for the application. You can copy the token there. 

In order to test, you need to invite the bot to your Discord server. Go to the oAuth2 sidebar option and under “scopes” at the bottom of the page click “bot.” A link will be generated. Copy and go to that link to invite the bot to your server (or share it with friends to invite it to theirs.)

## Coding your Functionality - Updates to the Medium Guide
It is important to note that many new Discord features were added after this was released. The build.gradle file should use a more recent dependency…

`
dependencies {
   compile 'net.dv8tion:JDA:4.2.0_194'
}
`
Because of this, some of the imports and usages have changed as well. 

Your Main file will follow this structure instead (ad…

```java
package app;

import net.dv8tion.jda.api.AccountType;
import net.dv8tion.jda.api.JDABuilder;
import javax.security.auth.login.LoginException;
import net.dv8tion.jda.api.events.message.MessageReceivedEvent;
import net.dv8tion.jda.api.hooks.ListenerAdapter;

public class Main extends ListenerAdapter{
   public static void main(String[] args) {
       JDABuilder builder = new JDABuilder(AccountType.BOT);
       String token = “your token here”;
       builder.setToken(token);
       builder.addEventListeners(
           new Main()
       );
       try {
           builder.build();
       } catch (LoginException e) {
           e.printStackTrace();
       }
   }
}
```
Notice the adjusted imports and that builder.addEventListeners is now plural and that deploying is done with builder.build();

For our project, I chose to create a listeners directory and store all files there. You can choose to follow that structure, follow the guide’s all-in-one structure, or do it on your own. 

In addition, our project uses a level of security to protect the token. In my code, there is a TokenLoader class which loads a text file containing the token. The token is read in at launch and ignored by git, keeping it offline and secure locally. If you need help with that, just ask!

