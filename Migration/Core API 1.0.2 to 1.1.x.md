# API Breaking Changes in Core v1.1.0

With the release of [Core v1.1.0](https://github.com/TiJ-code/Registermaschine/releases/tag/release-v1.1.0),
a major semantic change has been introduced regarding how custom instruction handlers can be implemented and distributed.

Existing implementatiosn will continue to work, as they are still based on recompiling the complete framework.
However, starting with v1.1.0, recompiling the entire framework is no longer required. A new plugin system has been
introduced, allowing custom functionality to be added through standalone extensions.

The new plugin system is the recommended approach for extending the Registermaschine.

> **Migration notice**
> Only migrate existing projects if they provide custom instruction handlers.
> Do **not** migrate projects that contain custom implementations of compilation components
> or other internal framework parts, as these are not supported by the plugin system.

---

## Migrating Custom Instruction Handlers To to a Plugin:

Follow these steps to migrate exisiting custom instruction handlers into a plugin.

1. Create a dedicated Maven project

Create a new Maven project that depends only on `registermaschien-api`.

Add the following dependency:

```xml
<dependency>
  <groupId>dk.tij.registermaschine</groupId>
  <artifactId>api</artifactId>
  <version>1.1.1</version>
</dependency>
```

The plugin project should not depend on the complete Registermaschine framework. All required extension points are provided through the API module.

2. Create the plugin entry point

Every plugin requires a main class implementing `IPlugin`.

Example:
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

The lifecycle methods are called by the framework:
- `onLoad()` \
  Called when the plugin is discovered and loaded.
- `onEnable(PluginContext)` \
  Called when the plugin is enabled. Use the provided `PluginContext` to register handlers and interact with the framework.
- `onDisable()` \
  Called when the plugin is disabled or unloaded.

3. Add the plugin descriptor

Every valid plugin must contain a `plugin.xml` descriptor file.

This file provides metadata about the plugin and specifies the fully qualified name of the plugin's main class.

Example:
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
Place this file directly in:
```text
src/main/resources/plugin.xml
```

Ensure that your Maven configuration includes the resources directory during the build process.

4. Register instruction handlers

Instruction handlers are registered through the `PluginContext` provided during plugin activation.

Example:
```java
// ...
  @Override
  public void onEnable(PluginContext context) {
    context.instructionRegistry().register( ExampleInstructionHandler.class );
  }
// ...
```

After registration, the framework will automatically make the custom instruction handlers available.

---

## Summary

The plugin system introduced in Core v1.1.0 separates extensions from the framework itself.
Custom instruction handlers can now be developed, packaged, and distributed independently without
requiring a complete framework rebuild.

For new extensions, the plugin system should be preferred over modifying or recompiling the core framework.


