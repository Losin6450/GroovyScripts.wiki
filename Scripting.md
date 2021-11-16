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
            sender.sendMessage("An exception was catched " + e.getMessage())
        }
        return false
    }
}
```

Registration of your command
```groovy
GroovyScripts.getCommandManager().registerCommand(new TestGroovyCommand())
```