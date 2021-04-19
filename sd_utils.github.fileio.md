# Table of Contents

* [sd\_utils.github.fileio](#sd_utils.github.fileio)
  * [get\_file](#sd_utils.github.fileio.get_file)

<a name="sd_utils.github.fileio"></a>
# sd\_utils.github.fileio

API for accessing files from github

<a name="sd_utils.github.fileio.get_file"></a>
## get\_file

```python
get_file(owner: str, repo: str, file_path: str, token: str = "") -> str
```

Gets a file from a repo

**Arguments**:

- `owner` _str_ - the owner of the repo
- `repo` _str_ - the name of the repo
- `file_path` _str_ - the path of the file relative to
  the root of the repo
- `token` _str_ - the github token used to authenticate.
  failure to provide one can result in rate limits
  or no access to a private repo

