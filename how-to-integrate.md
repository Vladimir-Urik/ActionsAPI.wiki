# How to integrate ActionsAPI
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

## So, how to do it.
