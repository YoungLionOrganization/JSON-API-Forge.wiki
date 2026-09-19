# SDK: cluster, circuit breaker ve bulk imzaları

[English](EN-Reference-SDK-Clusters) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

İmzalar kaynak dosyaların Python AST’sinden çıkarılmıştır; örnek olarak çalıştırılacak program değildir. `self`, sınıf instance’ı üzerinden çağrılırken ayrıca geçirilmez. `*` sonrasındaki argümanlar anahtar adıyla gönderilir. `async def` await edilir; dataclass alanları constructor parametrelerini de açıklar.

[Cluster ve bulk rehberi](SDK-Cluster-ve-Bulk).

Kaynak modül: `json_api_forge/enterprise.py`

## RoutingStrategy

```python
__str__ = str.__str__
__format__ = str.__format__
ROUND_ROBIN = 'round_robin'
RENDEZVOUS = 'rendezvous'
```

## ForgeEndpoint

| Alan | Tip | Varsayılan |
|---|---|---|
| `name` | `str` | Zorunlu |
| `base_url` | `str` | Zorunlu |
| `api_key` | `str \| None` | `None` |
| `weight` | `int` | `1` |
| `allow_insecure_http` | `bool` | `False` |

## CircuitBreakerPolicy

| Alan | Tip | Varsayılan |
|---|---|---|
| `failure_threshold` | `int` | `3` |
| `recovery_seconds` | `float` | `15.0` |

## BulkResult

| Alan | Tip | Varsayılan |
|---|---|---|
| `index` | `int` | Zorunlu |
| `value` | `T \| None` | `None` |
| `error` | `Exception \| None` | `None` |

### BulkResult.succeeded

```python
@property
def succeeded(self) -> bool: ...
```

## ForgeCluster

### ForgeCluster.__init__

```python
def __init__(self, endpoints: Sequence[ForgeEndpoint], *, strategy: RoutingStrategy=RoutingStrategy.ROUND_ROBIN, circuit_breaker: CircuitBreakerPolicy | None=None, client_factory: Callable[[ForgeEndpoint], ForgeClient] | None=None): ...
```

### ForgeCluster.request

```python
def request(self, method: str, path: str, *, routing_key: str | None=None, **kwargs: Any) -> ForgeResponse[Any]: ...
```

### ForgeCluster.call_operation

```python
def call_operation(self, project: str, operation: str, payload: Mapping[str, Any], *, routing_key: str | None=None, idempotency_key: str | None=None) -> ForgeResponse[Any]: ...
```

### ForgeCluster.bulk_create

```python
def bulk_create(self, project: str, resource: str, payloads: Iterable[Mapping[str, Any]], *, max_workers: int=8, max_items: int=10000, idempotency_key: Callable[[int, Mapping[str, Any]], str | None] | None=None, routing_key: Callable[[int, Mapping[str, Any]], str | None] | None=None) -> list[BulkResult[ForgeResponse[Any]]]: ...
```

### ForgeCluster.health_all

```python
def health_all(self) -> dict[str, ForgeResponse[Any] | Exception]: ...
```

### ForgeCluster.close

```python
def close(self) -> None: ...
```

### ForgeCluster.__enter__

```python
def __enter__(self) -> ForgeCluster: ...
```

### ForgeCluster.__exit__

```python
def __exit__(self, *_args: Any) -> None: ...
```

## AsyncForgeCluster

### AsyncForgeCluster.__init__

```python
def __init__(self, endpoints: Sequence[ForgeEndpoint], *, strategy: RoutingStrategy=RoutingStrategy.ROUND_ROBIN, circuit_breaker: CircuitBreakerPolicy | None=None, client_factory: Callable[[ForgeEndpoint], AsyncForgeClient] | None=None): ...
```

### AsyncForgeCluster.request

```python
async def request(self, method: str, path: str, *, routing_key: str | None=None, **kwargs: Any) -> ForgeResponse[Any]: ...
```

### AsyncForgeCluster.call_operation

```python
async def call_operation(self, project: str, operation: str, payload: Mapping[str, Any], *, routing_key: str | None=None, idempotency_key: str | None=None) -> ForgeResponse[Any]: ...
```

### AsyncForgeCluster.bulk

```python
async def bulk(self, operations: Iterable[Callable[[], Awaitable[T]]], *, concurrency: int=16, max_items: int=10000) -> list[BulkResult[T]]: ...
```

### AsyncForgeCluster.health_all

```python
async def health_all(self) -> dict[str, ForgeResponse[Any] | Exception]: ...
```

### AsyncForgeCluster.aclose

```python
async def aclose(self) -> None: ...
```

### AsyncForgeCluster.__aenter__

```python
async def __aenter__(self) -> AsyncForgeCluster: ...
```

### AsyncForgeCluster.__aexit__

```python
async def __aexit__(self, *_args: Any) -> None: ...
```


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`python-library/json_api_forge/enterprise.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/enterprise.py)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
