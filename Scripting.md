# GroovyScripts Object

In your file you can type GroovyScripts to access the GroovyScripts instance

# Commands

Command Class
```groovy
import me.losin6450.plugin.groovyscripts.Command
import org.bukkit.command.CommandSender

class TestGroovyCommand extends Command {

    TestGroovyCommand(){
        super("testgroovy", "test groovy command", "/testgroovy", new ArrayList())
    }

    boolean execute(CommandSender sender, String commandLabel, String[] args) {
        try {
            sender.sendMessage("Hello from test groovy command")
            return true
        } catch (Exception e){
            e.printStackTrace()
        }
        return false
    }
}
```

Registration of your command
```groovy
GroovyScripts.getCommandManager().registerCommand(new TestGroovyCommand())
```

# Events

To listen to events is pretty simple just do
```groovy
import org.bukkit.event.player.AsyncPlayerChatEvent

GroovyScripts.getEventManager().addListener(AsyncPlayerChatEvent.class, {event -> println event.getPlayer().getName() + " wrote " + event.getMessage()})
```

# ShutdownManager
The ShutdownManager can be used to execute code for when a script gets reloaded or when the server stops.

Example:
```groovy
GroovyScripts.getShutdownManager().add({not_important -> 
    println "The script " + CURRENTSCRIPT.getName() + " is stopping"
})
```