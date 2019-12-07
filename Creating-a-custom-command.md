To create a custom command, first create a public static function inside the `BotCommands.java` class. Here is an example of a function:
```java
public static void myCommand() {
// Do something
}
```

The `registerCommand()` method takes two arguments: a runnable, and any number of command aliases. Here is an example:

```java
registerCommand(() -> BotCommands.myCommand(), "mycommand", "mycommandalias");
```
IDEA will swap the lambda for a method reference wherever possible.

We will place this inside the `doCommand()` method, found in `ChatPicker.java`, where you will find the rest of the commands.