# Table of Contents

* [sd\_utils.plugins.plugin\_manager](#sd_utils.plugins.plugin_manager)
  * [PluginManager](#sd_utils.plugins.plugin_manager.PluginManager)
    * [register](#sd_utils.plugins.plugin_manager.PluginManager.register)
    * [run](#sd_utils.plugins.plugin_manager.PluginManager.run)
    * [iterate\_all](#sd_utils.plugins.plugin_manager.PluginManager.iterate_all)
    * [get\_on\_search\_params](#sd_utils.plugins.plugin_manager.PluginManager.get_on_search_params)
    * [get\_on\_find\_params](#sd_utils.plugins.plugin_manager.PluginManager.get_on_find_params)
    * [get\_on\_register\_params](#sd_utils.plugins.plugin_manager.PluginManager.get_on_register_params)
    * [get\_on\_iterate\_params](#sd_utils.plugins.plugin_manager.PluginManager.get_on_iterate_params)

<a name="sd_utils.plugins.plugin_manager"></a>
# sd\_utils.plugins.plugin\_manager

<a name="sd_utils.plugins.plugin_manager.PluginManager"></a>
## PluginManager

```python
class PluginManager()
```

<a name="sd_utils.plugins.plugin_manager.PluginManager.register"></a>
#### register

```python
 | @final
 | register(name: str, on_register_params: dict = {}, **kwargs)
```

decorator for registering a plugin to this instance of a
plugin manager

**Arguments**:

- `name` _str_ - the name to register this plugin under
- `**kwargs` - parameters to be passed to the plugin
  class when constructed

<a name="sd_utils.plugins.plugin_manager.PluginManager.run"></a>
#### run

```python
 | @final
 | run(name: str, on_search_params: dict = {}, on_find_params: dict = {}) -> Any
```

runs a given plugin.

Note: this function iterates over all plugins and will call the
on_search for each plugin before executing the on_find hook
for the plugin being searched for.

This function should not be used just to iterate over every plugin.
instead the iterate_all function should be used

**Arguments**:

- `name` _str_ - the name of the plugin to run
- `on_search_params` _dict_ - parameters to pass to
  the get_on_search_params function
- `on_find_params` _dict_ - parameters to pass to
  the get_on_find_params functions
  

**Returns**:

- `Any` - The value returned by running the to_find
  function of the called plugin

<a name="sd_utils.plugins.plugin_manager.PluginManager.iterate_all"></a>
#### iterate\_all

```python
 | @final
 | iterate_all(on_iterate_params: dict = {})
```

Iterates over all the plugins without directly calling
one of them. Only hook used is on_iterate

**Arguments**:

- `on_iterate_params` _dict_ - a list of parameters to pass
  to the on_iterate hook

<a name="sd_utils.plugins.plugin_manager.PluginManager.get_on_search_params"></a>
#### get\_on\_search\_params

```python
 | get_on_search_params(name: str, **kwargs) -> Any
```

function that generates parameters for the on
search function of a plugin given its name

**Arguments**:

- `name` _str_ - the name of the command to
  call on_search for
- `**kwargs` - any arguments sent from the run
  function
  

**Returns**:

- `Any` - the arguments to be sent to the on_search function

<a name="sd_utils.plugins.plugin_manager.PluginManager.get_on_find_params"></a>
#### get\_on\_find\_params

```python
 | get_on_find_params(name: str, **kwargs) -> Any
```

function that generates parameters for the on
find function of a plugin given its name

**Arguments**:

- `name` _str_ - the name of the command to
  call on_find for
- `**kwargs` - any arguments sent from the run
  function
  

**Returns**:

- `Any` - the arguments to be sent to the on_find function

<a name="sd_utils.plugins.plugin_manager.PluginManager.get_on_register_params"></a>
#### get\_on\_register\_params

```python
 | get_on_register_params(name: str, **kwargs) -> Any
```

function that generates parameters for the on
register function of a plugin given its name

**Arguments**:

- `name` _str_ - the name of the command to
  call on_register for
- `**kwargs` - any arguments sent from the
  register function
  

**Returns**:

- `Any` - the arguments to be sent to the
  on_register function

<a name="sd_utils.plugins.plugin_manager.PluginManager.get_on_iterate_params"></a>
#### get\_on\_iterate\_params

```python
 | get_on_iterate_params(name: str, **kwargs) -> Any
```

function that generates parameters for the on
iterate_all function of a plugin given its name

**Arguments**:

- `name` _str_ - the name of the command to
  call iterate_all for
- `**kwargs` - any arguments sent from the
  iterate_all function
  

**Returns**:

- `Any` - the arguments to be sent to the
  iterate_all function

