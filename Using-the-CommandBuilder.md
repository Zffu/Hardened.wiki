**Warning:** Making your own Command implementation is prefered if you care about performance.

The `CommandBuilder` allows you to create a fully featured command in just a few lines of code.

## 1 - Creating your own `CommandBuilder` instance
The first step to make a command using the builder is to make a builder for that command.

```java
CommandBuilder builder = new CommandBuilder("test");
```

In this example, a builder for a command with the primary name "test" was created.

You can add aliases like this:
```java
CommandBuilder builder = new CommandBuilder("test", "testalias1", "testalias2");
```

## 2 - Adding the wanted properties
Now that you've made the builder you can add properties to it.

For example, if you want to make your command only for players and require the "test.permission" permission, you can do:
```java
builder.allowed(InvokerType.PLAYER) // Only allows players
.permsision("test.permission") // Requires the permission
```


