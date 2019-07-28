First, open the **chatPicker** class and find the block of "else if" statements. Add your own like this:
```java
else if (message.equalsIgnoreCase("mycommand") || message.equalsIgnoreCase("mycommandalias")) {
                BotCommands.myCommand();
            }
```
We then go into **BotCommands** and add our code that will be executed:
```java
public static void myCommand() {
    player().sendMessage(new TextComponentString(TextFormatting.DARK_GREEN + "Hello world!"));
}
```
You can use `player()` or `BotCommands.player()` to get a reference to the current affected player's `EntityPlayerMP` entity.