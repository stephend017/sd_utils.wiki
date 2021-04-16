# Table of Contents

* [sd\_utils.logger](#sd_utils.logger)
  * [create\_logger](#sd_utils.logger.create_logger)

<a name="sd_utils.logger"></a>
# sd\_utils.logger

<a name="sd_utils.logger.create_logger"></a>
#### create\_logger

```python
create_logger(path: str, level: int = logging.INFO) -> logging.Logger
```

Creates a logger for a given file path
Note: `path` should be `__file__` in most cases

**Arguments**:

- `path` _str_ - the path of the file (common use is `__file__`)
- `level` _int_ - the level of message to use in the logger (see
  logging for constants)
  

**Returns**:

- `logging.Logger` - The logger created for the given file

