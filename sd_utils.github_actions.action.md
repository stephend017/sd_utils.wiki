# Table of Contents

* [sd\_utils.github\_actions.action](#sd_utils.github_actions.action)
  * [GithubAction](#sd_utils.github_actions.action.GithubAction)
    * [owner](#sd_utils.github_actions.action.GithubAction.owner)
    * [repo](#sd_utils.github_actions.action.GithubAction.repo)
    * [inputs](#sd_utils.github_actions.action.GithubAction.inputs)

<a name="sd_utils.github_actions.action"></a>
# sd\_utils.github\_actions.action

<a name="sd_utils.github_actions.action.GithubAction"></a>
## GithubAction

```python
class GithubAction()
```

Metadata class about a github action

<a name="sd_utils.github_actions.action.GithubAction.owner"></a>
### owner

```python
 | @property
 | owner() -> str
```

The owner of the github action's source repo

<a name="sd_utils.github_actions.action.GithubAction.repo"></a>
### repo

```python
 | @property
 | repo() -> str
```

The source repo of this github action

<a name="sd_utils.github_actions.action.GithubAction.inputs"></a>
### inputs

```python
 | @property
 | inputs() -> Dict[str, Any]
```

All the inputs defined by the action 
file stored as a dictionary

