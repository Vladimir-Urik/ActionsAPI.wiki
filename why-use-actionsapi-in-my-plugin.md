# Why use ActionsAPI in my plugin?
- You don't need to implament many hooks to other plugins (if you don't need them)
- To offer your users more customization options

## Example Usage

Configuration file:
```yaml
command_name:
  actions:
    - "[player:command] clearchat"
    - "[player:message] &cHelp"
    - "[player:message] &f"
    - "[player:message] &f/help"
```

Code:
```java
Player p = (Player) sender;
YamlConfiguration configuration = YamlConfiguration.loadConfiguration(file);
List<String> actions = configuration.getStringList("command_name.actions");

for(String action: actions) {
  ActionsAPI.runAction(p, action);
}
```

***

**Yeah. It's that simple.** \
Now imagine for example that you are working on a daily rewards plugin and the user simply wants to implement in his npc that when he clicks on it a reward is picked up and his npc plugin supports ActionsAPI. When you implament ActionsEpansion into your plugin he will be able to use simply action string. This will also support better inter-plugin functionality. **Your plugin will have many times more usage thanks to this library!**