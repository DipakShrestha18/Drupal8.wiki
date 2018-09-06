* Plugin
* Plugin Types
* Plugin Manager
* Plugin Consumer

The plugin system consists of four major components:

**Plugin Types:** Plugins that perform similar functionality are of the same plugin type. All blocks, for example, are plugins of the block plugin type. When creating a plugin, information about which interface to implement, the mechanisms used for discovery and instantiation, and how the plugin is used by the application are provided by the plugin type. Read more about plugin types.

**Plugin Discovery:** The process of locating the definition of, and metadata for, all plugins of a given type. When creating a new plugin type you'll need to define the discovery mechanism. When implementing a plugin you'll need to know which discovery mechanism it's using so you know how to ensure your plugin can be discovered. Learn more about plugin discovery.

**Plugin Factory:** Responsible for instantiating a specific plugin(s) and returning a usable instance to the code making use of the provided functionality. You'll need to know about plugin factories when defining a new plugin type. When implementing a plugin, it's helpful--but not essential--to understand how a plugin factory works. Learn more about plugin instantiation.

**Plugins:** Individual units of functionality that adhere to a specific plugin type definition. For example, each block available on your site is representative of an individual block plugin. If you want to add new functionality to an existing tool you probably want to implement a new plugin. Learn more about implementing plugins of any type.

## How to discover existing plugins types
### Use Drupal Console
Using Drupal Console you can get a list of all the plugin types defined for a specific application. This'll give you a list of plugin types relative to the modules installed in your current application.

`drupal debug:plugin`

### Based on annotations
Almost (but not all) plugin types use annotated class discovery. In addition, annotations in Drupal are currently only used for the plugin system. As such, you can look at the list of annotation classes and get a pretty good idea of available plugin types.

[List of annotation classes](https://api.drupal.org/api/drupal/core%21core.api.php/group/annotation)

There are a handful of plugin types that use YAML discovery. The best way I know of to discover which those are right now is to search for all usages of `\Drupal\Core\Plugin\Discovery\YamlDiscovery` in your code base. This should help you discover the plugin manager class, and thereby the plugin type.

### Look for plugin manager services
You can use the list of services [here](https://api.drupal.org/api/drupal/services) and search for any prefixed with plugin.manager.. This isn't foolproof because there is no requirement that a plugin manager is named with this prefix, but it is a best practice. That should point you to the plugin manager class, and thereby the plugin type.

