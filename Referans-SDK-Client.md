# SDK: ForgeClient ve AsyncForgeClient tam imzaları

[English](EN-Reference-SDK-Clients) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

İmzalar kaynak dosyaların Python AST’sinden çıkarılmıştır; örnek olarak çalıştırılacak program değildir. `self`, sınıf instance’ı üzerinden çağrılırken ayrıca geçirilmez. `*` sonrasındaki argümanlar anahtar adıyla gönderilir. `async def` await edilir; dataclass alanları constructor parametrelerini de açıklar.

[Sync/async kullanım](SDK-Sync-ve-Async), [retry ve hatalar](SDK-Retry-ve-Hatalar).

Kaynak modül: `json_api_forge/client.py`

## ForgeClient

### ForgeClient.__init__

```python
def __init__(self, base_url: str, *, api_key: str | None=None, timeout: float=10.0, max_response_bytes: int=8 * 1024 * 1024, allow_insecure_http: bool=False, transport: httpx.BaseTransport | None=None, retry_policy: RetryPolicy | None=None, observer: Callable[[RequestAttempt], None] | None=None): ...
```

### ForgeClient.request

```python
def request(self, method: str, path: str, *, json_body: Any=None, files: Mapping[str, Any] | None=None, params: Mapping[str, Any] | None=None, headers: Mapping[str, str] | None=None, request_id: str | None=None, idempotency_key: str | None=None, expect_json: bool=True, max_response_bytes: int | None=None) -> ForgeResponse[Any]: ...
```

### ForgeClient.health

```python
def health(self) -> ForgeResponse[JsonObject]: ...
```

### ForgeClient.metadata

```python
def metadata(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### ForgeClient.list_items

```python
def list_items(self, project: str, resource: str, *, params: Mapping[str, Any] | None=None) -> ForgeResponse[JsonObject]: ...
```

### ForgeClient.get_item

```python
def get_item(self, project: str, resource: str, item_id: str) -> ForgeResponse[JsonObject]: ...
```

### ForgeClient.create_item

```python
def create_item(self, project: str, resource: str, payload: Mapping[str, Any], *, idempotency_key: str | None=None): ...
```

### ForgeClient.update_item

```python
def update_item(self, project: str, resource: str, item_id: str, payload: Mapping[str, Any], *, replace: bool=False): ...
```

### ForgeClient.delete_item

```python
def delete_item(self, project: str, resource: str, item_id: str): ...
```

### ForgeClient.call_operation

```python
def call_operation(self, project: str, operation: str, payload: Mapping[str, Any], *, idempotency_key: str | None=None): ...
```

### ForgeClient.iter_items

```python
def iter_items(self, project: str, resource: str, *, params: Mapping[str, Any] | None=None, page_size: int=100, max_items: int=10000) -> Iterator[JsonObject]: ...
```

### ForgeClient.close

```python
def close(self) -> None: ...
```

### ForgeClient.__enter__

```python
def __enter__(self) -> ForgeClient: ...
```

### ForgeClient.__exit__

```python
def __exit__(self, *_args) -> None: ...
```

## AsyncForgeClient

### AsyncForgeClient.__init__

```python
def __init__(self, base_url: str, *, api_key: str | None=None, timeout: float=10.0, max_response_bytes: int=8 * 1024 * 1024, allow_insecure_http: bool=False, transport: httpx.AsyncBaseTransport | None=None, retry_policy: RetryPolicy | None=None, observer: Callable[[RequestAttempt], None] | None=None): ...
```

### AsyncForgeClient.request

```python
async def request(self, method: str, path: str, *, json_body: Any=None, files: Mapping[str, Any] | None=None, params: Mapping[str, Any] | None=None, headers: Mapping[str, str] | None=None, request_id: str | None=None, idempotency_key: str | None=None, expect_json: bool=True, max_response_bytes: int | None=None) -> ForgeResponse[Any]: ...
```

### AsyncForgeClient.health

```python
async def health(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncForgeClient.metadata

```python
async def metadata(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncForgeClient.list_items

```python
async def list_items(self, project: str, resource: str, *, params: Mapping[str, Any] | None=None): ...
```

### AsyncForgeClient.get_item

```python
async def get_item(self, project: str, resource: str, item_id: str): ...
```

### AsyncForgeClient.create_item

```python
async def create_item(self, project: str, resource: str, payload: Mapping[str, Any], *, idempotency_key: str | None=None): ...
```

### AsyncForgeClient.update_item

```python
async def update_item(self, project: str, resource: str, item_id: str, payload: Mapping[str, Any], *, replace: bool=False): ...
```

### AsyncForgeClient.delete_item

```python
async def delete_item(self, project: str, resource: str, item_id: str): ...
```

### AsyncForgeClient.call_operation

```python
async def call_operation(self, project: str, operation: str, payload: Mapping[str, Any], *, idempotency_key: str | None=None): ...
```

### AsyncForgeClient.aclose

```python
async def aclose(self) -> None: ...
```

### AsyncForgeClient.__aenter__

```python
async def __aenter__(self) -> AsyncForgeClient: ...
```

### AsyncForgeClient.__aexit__

```python
async def __aexit__(self, *_args) -> None: ...
```


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`python-library/json_api_forge/client.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/client.py)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
