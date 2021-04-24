# Table of Contents

* [sd\_utils.func](#sd_utils.func)
  * [create\_function](#sd_utils.func.create_function)

<a name="sd_utils.func"></a>
# sd\_utils.func

<a name="sd_utils.func.create_function"></a>
## create\_function

```python
create_function(name, signature, callback)
```

Dynamically creates a function that wraps a call to *callback*, based
on the provided *signature*.
Note that only default arguments with a value of `None` are supported. Any
other value will raise a `TypeError`.

