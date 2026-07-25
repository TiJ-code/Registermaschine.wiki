With the release of [Core v1.1.0](https://github.com/TiJ-code/Registermaschine/releases/tag/release-v1.1.0) a big semantic change
on how custom instruction handlers can work is introduced.

Existing implementations remain working, since they recompile the whole project.

With version v1.1.0 there is no need to recompile the whole framework, since there is a new concept of plugins.

It is recommended to use this new system.

**Only migrate your existing project if you have custom instruction handlers.**
**Do not migrate to a plugin, if you have custom implementations of compilation parts etc.**

Migration steps:
1. Create a new Maven project that depends only on `registermaschine-api`
  ```xml
  <dependency>
  <dependency>
    <groupId>dk.tij.registermaschine</groupId>
    <artifactId>api</artifactId>
    <version>1.1.1</version>
  </dependency>
  ```

2. Create a "main" class for your plugin, similar to this
```java
public class RegistermaschinePlugin implements IPlugin {
  @Override
  public void onLoad() {

  }

  @Override
  public void onEnable(PluginContext context) {

  }

  @Override
  public void onDisable() {

  }
}
```

3. Each plugin is only valid if it contains a `plugin.xml` file.
  This file contains meta information about your plugin and a reference to your configured "main" class.
```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE plugin SYSTEM "dtd/plugin.dtd">
<plugin version="1">
  <name>Example Plugin</name>
  <description>Example Description</description>
  <version>1.0.0</version>
  <author>You</author>
  <main>com.example.plugin.RegistermaschinePlugin</main>
</plugin>
```
  This file can be directly placed in your `src/main/resources` directory. Do not forget to add resource directory to your Maven build config.

4. Register each of your instruction handlers
```java
// ...
  @Override
  public void onEnable(PluginContext context) {
    context.instructionRegistry().register( ExampleInstructionHandler.class );
  }
// ...
```

