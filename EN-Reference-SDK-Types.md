# SDK: models, errors, retry policy and integrations

**English** · [Türkçe](Referans-SDK-Tipler) · [Languages / Diller](Home)

> **Scope:** JSON API Forge 0.5.1 · **Source review:** 17 September 2026 · **Language:** English

Signatures are extracted from source Python AST and are reference declarations, not a runnable program. Do not pass `self` explicitly when calling an instance. Arguments after `*` are keyword-only. Await `async def` methods. Dataclass fields also describe constructor parameters.

[Errors/retries](EN-SDK-Retries-and-Errors), [DDM/YoungLion](EN-SDK-YoungLion-and-DDM).

Source module: `json_api_forge/models.py`

## ForgeResponse

| Field | Type | Default |
|---|---|---|
| `data` | `T` | Required |
| `status_code` | `int` | Required |
| `request_id` | `str \| None` | Required |
| `idempotent_replay` | `bool` | `False` |
| `cache_status` | `str \| None` | `None` |

## RequestAttempt

| Field | Type | Default |
|---|---|---|
| `method` | `str` | Required |
| `path` | `str` | Required |
| `attempt` | `int` | Required |
| `elapsed_seconds` | `float` | Required |
| `status_code` | `int \| None` | Required |
| `request_id` | `str \| None` | Required |
| `error` | `str \| None` | Required |


Source module: `json_api_forge/errors.py`

## ForgeError

Inherits behavior from its base class; see the source and error guide.

## ForgeTransportError

Inherits behavior from its base class; see the source and error guide.

## ForgeResponseTooLarge

Inherits behavior from its base class; see the source and error guide.

## ForgeClusterUnavailable

Inherits behavior from its base class; see the source and error guide.

## ForgeIntegrationError

Inherits behavior from its base class; see the source and error guide.

## ForgeSessionError

Inherits behavior from its base class; see the source and error guide.

## ForgeHTTPError

| Field | Type | Default |
|---|---|---|
| `status_code` | `int` | Required |
| `detail` | `Any` | Required |
| `request_id` | `str \| None` | `None` |
| `retry_after` | `str \| None` | `None` |


Source module: `json_api_forge/options.py`

## RetryPolicy

| Field | Type | Default |
|---|---|---|
| `max_attempts` | `int` | `3` |
| `backoff_seconds` | `float` | `0.2` |
| `max_backoff_seconds` | `float` | `2.0` |
| `multiplier` | `float` | `2.0` |
| `jitter_ratio` | `float` | `0.15` |
| `retry_statuses` | `frozenset[int]` | `field(default_factory=lambda: frozenset({408, 425, 429, 502, 503, 504}))` |

### RetryPolicy.permits

```python
def permits(self, method: str, *, idempotency_key: str | None) -> bool: ...
```

### RetryPolicy.delay

```python
def delay(self, failed_attempt: int, *, retry_after: str | None=None) -> float: ...
```


Source module: `json_api_forge/integrations/ddm.py`

## DDMForgeClient

### DDMForgeClient.__init__

```python
def __init__(self, client: ForgeClient): ...
```

### DDMForgeClient.request

```python
def request(self, method: str, path: str, **kwargs: Any) -> ForgeResponse[Any]: ...
```

### DDMForgeClient.call_operation

```python
def call_operation(self, project: str, operation: str, payload: Any, *, idempotency_key: str | None=None): ...
```

### DDMForgeClient.close

```python
def close(self) -> None: ...
```

### DDMForgeClient.__enter__

```python
def __enter__(self) -> DDMForgeClient: ...
```

### DDMForgeClient.__exit__

```python
def __exit__(self, *_args: Any) -> None: ...
```

## AsyncDDMForgeClient

### AsyncDDMForgeClient.__init__

```python
def __init__(self, client: AsyncForgeClient): ...
```

### AsyncDDMForgeClient.request

```python
async def request(self, method: str, path: str, **kwargs: Any) -> ForgeResponse[Any]: ...
```

### AsyncDDMForgeClient.call_operation

```python
async def call_operation(self, project: str, operation: str, payload: Any, *, idempotency_key: str | None=None): ...
```

### AsyncDDMForgeClient.aclose

```python
async def aclose(self) -> None: ...
```

### AsyncDDMForgeClient.__aenter__

```python
async def __aenter__(self) -> AsyncDDMForgeClient: ...
```

### AsyncDDMForgeClient.__aexit__

```python
async def __aexit__(self, *_args: Any) -> None: ...
```


Source module: `json_api_forge/integrations/younglion.py`

## YoungLionForgeClient

### YoungLionForgeClient.create_item

```python
def create_item(self, project: str, resource: str, payload: Any, *, idempotency_key: str | None=None): ...
```

### YoungLionForgeClient.update_item

```python
def update_item(self, project: str, resource: str, item_id: str, payload: Any): ...
```

### YoungLionForgeClient.list_items

```python
def list_items(self, project: str, resource: str, *, params: Mapping[str, Any] | None=None): ...
```

### YoungLionForgeClient.connect

```python
@classmethod
def connect(cls, base_url: str, **kwargs: Any) -> YoungLionForgeClient: ...
```

### YoungLionForgeClient.close

```python
def close(self) -> None: ...
```

### YoungLionForgeClient.__enter__

```python
def __enter__(self) -> YoungLionForgeClient: ...
```

### YoungLionForgeClient.__exit__

```python
def __exit__(self, *_args: Any) -> None: ...
```


## Sources and verification

This page describes the behavior at the pinned commits below. Recheck these contracts when upgrading.

- [`python-library/json_api_forge/models.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/models.py)
- [`python-library/json_api_forge/errors.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/errors.py)
- [`python-library/json_api_forge/options.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/options.py)
- [`python-library/json_api_forge/integrations/ddm.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/integrations/ddm.py)
- [`python-library/json_api_forge/integrations/younglion.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/integrations/younglion.py)

---

[English home](EN-Home) · [All English pages](EN-Contents) · [Version maintenance](EN-Wiki-Maintenance)
