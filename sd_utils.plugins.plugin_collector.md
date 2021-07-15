# Table of Contents

* [sd\_utils.plugins.plugin\_collector](#sd_utils.plugins.plugin_collector)
  * [collect\_plugins](#sd_utils.plugins.plugin_collector.collect_plugins)

<a name="sd_utils.plugins.plugin_collector"></a>
# sd\_utils.plugins.plugin\_collector

<a name="sd_utils.plugins.plugin_collector.collect_plugins"></a>
## collect\_plugins

```python
collect_plugins(registering_file: str, registering_file_name: str, cls: ClassVar[PluginBase] = PluginBase, exclude_files: List[str] = [], assert_one_per_source: bool = True) -> List[str]
```

collects all the plugins of a given type in the given directory
then returns the list of plugins processed

**Arguments**:

- `registering_file` _str_ - should be `__file__` of the calling file
- `registering_file_name` _str_ - should be `__name__` of the calling file
- `cls` _ClassVar[PluginBase]_ - the type of plugin to collect
- `exclude_files` _List[str]_ - any file to exclude from being collected
  as a plugin
- `assert_one_per_source` _bool_ - asserts that only 1 plugin may be
  defined in each source file
  

**Returns**:

- `List[str]` - a list of all the plugin files collected. should be
  stored in the calling files `__all__` variable

