# Table of Contents

* [sd\_utils.plugins.plugin\_base](#sd_utils.plugins.plugin_base)
  * [PluginBase](#sd_utils.plugins.plugin_base.PluginBase)
    * [on\_register](#sd_utils.plugins.plugin_base.PluginBase.on_register)
    * [on\_search](#sd_utils.plugins.plugin_base.PluginBase.on_search)
    * [on\_find](#sd_utils.plugins.plugin_base.PluginBase.on_find)
    * [on\_iterate](#sd_utils.plugins.plugin_base.PluginBase.on_iterate)

<a name="sd_utils.plugins.plugin_base"></a>
# sd\_utils.plugins.plugin\_base

<a name="sd_utils.plugins.plugin_base.PluginBase"></a>
## PluginBase

```python
class PluginBase()
```

<a name="sd_utils.plugins.plugin_base.PluginBase.on_register"></a>
#### on\_register

```python
 | on_register(data: Any = None)
```

runs when this plugin is registered with
the plugin manager

**Arguments**:

- `data` _Any_ - any parameters passed to this
  plugin from the plugin manager

<a name="sd_utils.plugins.plugin_base.PluginBase.on_search"></a>
#### on\_search

```python
 | on_search(data: Any = None)
```

runs when the manager begins a query for
any plugin.

**Arguments**:

- `data` _Any_ - any parameters passed to this
  plugin from the plugin manager

<a name="sd_utils.plugins.plugin_base.PluginBase.on_find"></a>
#### on\_find

```python
 | on_find(data: Any = None) -> Any
```

runs when the manager specifically queries this plugin

**Arguments**:

- `data` _Any_ - any parameters passed to this
  plugin from the plugin manager

<a name="sd_utils.plugins.plugin_base.PluginBase.on_iterate"></a>
#### on\_iterate

```python
 | on_iterate(data: Any = None)
```

runs when the manager specifically calls iterate_all

**Arguments**:

- `data` _Any_ - any parameters passed to this
  plugin from the plugin manager

