# Developers's document
## Create A Placeholder
Placeholder is something uses to display player's stats without using prefix/suffix.

First, you'll need to extends ``PlaceholderListener`` class. You'll have a constructor, and a void method ``onCalled``.
#### 1. Constructor:
``lookupName``: The name that ``PlaceholderManager`` will search for (a.k.a group name)
#### 2. ``onCalled(Player, String)``
``Player``: The player to get placeholder output<br>
``String``: The data after ``:``. For example, ``%test:hello%`` will returns ``hello`` instead of ``test:hello``

## Get your message
In nahkdAPI ``PlaceholderManager``, you'll have 3 ``parse`` method:
- ``parse(String, Player)``: Basic parser, which is perfectly fit on ``PlaceholderListener#onCalled``, escapes using ``\``
- ``parse(String, ConfigurationSection)``: A special parser, uses ``$[config.path]``, escapes using ``^``
- ``parse(String, Player, ConfigurationSection)``: Both

## Example
```java
class ExamplePlaceholderListener extends PlaceholderManager {
	public ExamplePlaceholderListener() {
		super("example");
	}

	@Override
	public String onCalled(Player player, String dataString) {
		return dataString;
	}
}
class MainExamplePlugin extends JavaPlugin {
	@Override
	public void onEnable() {
		PlaceholderManager.register(new ExamplePlaceholderListener());
	}
}
class MainExampleCommand implements CommandExecutor {
	@Override
	public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
		if (sender instanceof Player) {
			Player player = (Player) sender;
			player.sendMessage(PlaceholderManager.parse("%example:test%", player));
		} else sender.sendMessge("§cSorry but you're not player");
		return true;
	}
}
```