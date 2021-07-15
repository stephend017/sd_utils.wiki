# Table of Contents

* [sd\_utils.api.rate\_limit](#sd_utils.api.rate_limit)
  * [RateLimit](#sd_utils.api.rate_limit.RateLimit)
    * [can\_make\_request](#sd_utils.api.rate_limit.RateLimit.can_make_request)
    * [make\_request](#sd_utils.api.rate_limit.RateLimit.make_request)
    * [request\_wait\_time](#sd_utils.api.rate_limit.RateLimit.request_wait_time)

<a name="sd_utils.api.rate_limit"></a>
# sd\_utils.api.rate\_limit

<a name="sd_utils.api.rate_limit.RateLimit"></a>
## RateLimit

```python
class RateLimit()
```

<a name="sd_utils.api.rate_limit.RateLimit.can_make_request"></a>
### can\_make\_request

```python
 | can_make_request() -> bool
```

Returns true if the rate limit will not be exceeded
by making another request

<a name="sd_utils.api.rate_limit.RateLimit.make_request"></a>
### make\_request

```python
 | make_request() -> None
```

increments the can make request counter

<a name="sd_utils.api.rate_limit.RateLimit.request_wait_time"></a>
### request\_wait\_time

```python
 | request_wait_time() -> int
```

Returns the time in microseconds to wait before the next request

