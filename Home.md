本 Wiki 将引导你如何使用 MiniGame 中的各种功能。

## 使用项目
1. 添加 `Lss233.Mirror();` 仓库
```xml
        <repository>
            <id>lss233-repo</id>
            <name>Lss233's Mirror</name>
            <url>https://lss233.littleservice.cn/repositories/minecraft</url>
        </repository>
```
2. 添加依赖
```xml
    <groupId>com.lss233</groupId>
    <artifactId>MiniGame</artifactId>
    <version>2.0-SNAPSHOT</version>
```
请将 `2.0-SNAPSHOT` 换成最新的版本号：[![Release](https://jitpack.io/v/lss233/MiniGame.svg)](https://jitpack.io/#com.lss233/MiniGame)

3. 在你的插件的 `plugin.yml` 中加入如下语句:
```yaml
softdepend: [MiniGame]
commands:
    你的插件名:
        description: 用户命令
    你的插件名admin:
        description: 管理员命令
```
其中，将 `你的插件名` 修改为 `plugin.yml` 中 `name` 一致的值。  
本项目将会根据此规则注册命令。  
如果你不爽的话，可以用 `aliases` 来注册别名。  

4. 在你插件的主类中与本项目对接  
```java
    @Override
    public void onEnable() {
        if(!getServer().getPluginManager().isPluginEnabled("MiniGame") || !getServer().getPluginManager().isPluginEnabled("ProtocolLib")){
            getLogger().severe("本插件需要 ProtocolLib 和 MiniGame 才能使用。请先确保服务器内已启用 MiniGame 和 ProtocolLib 插件。");
            getLogger().severe("本插件先告辞了。");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        plugin = PluginManager.registerPlugin(this, YourArenaOptions.class); // 竞技场设置
        new AdminCommandExecutor(plugin, getName() + "admin"); // 补充管理员命令 (若不需要，可以删除)
        new UserCommandExecutor(plugin, getName()); // 补充用户命令 (若不需要，可以删除)
        plugin.enable(); // 注册命令与事件、载入配置
        getServer().getPluginManager().registerEvents(new GameLogicListener(), this); // 监听来自本项目的事件
    }

    @Override
    public void onDisable() {
        getLogger().info("保存竞技场状态……");
        plugin.getGameManager().forceShutdown(); // 强制关闭所有竞技场以保障玩家数据被正确恢复
        plugin.getGameManager().saveConfig(); // 保存配置文件
        getLogger().info("竞技场已保存完毕。");
    }
```
其中， `YourArenaOptions` 是由你自定义的竞技场设置类，它应该继承 `GameOptions`类，并实现 `deserialize(Map<String, Object> map)` 方法。  
`AdminCommandExecutor` 和 `UserCommandExecutor` 是用于拓展本项目自带命令的命令处理器，他们应该继承 `GameCommandExecutor`类。

至此，一个小游戏插件就成型了。关于更多细节，请参阅 Javadoc 或者其他章节。