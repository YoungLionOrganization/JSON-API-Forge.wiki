# SDK: EditorControlPlaneClient tam imzaları

[English](EN-Reference-SDK-Control-Plane) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

İmzalar kaynak dosyaların Python AST’sinden çıkarılmıştır; örnek olarak çalıştırılacak program değildir. `self`, sınıf instance’ı üzerinden çağrılırken ayrıca geçirilmez. `*` sonrasındaki argümanlar anahtar adıyla gönderilir. `async def` await edilir; dataclass alanları constructor parametrelerini de açıklar.

[Control-plane SDK rehberi](SDK-Control-Plane), [HTTP endpointleri](Referans-Control-Plane). `_ControlPlaneBase` altında listelenen public metotlar iki client tarafından devralınır.

Kaynak modül: `json_api_forge/control_plane.py`

## _ControlPlaneBase

### _ControlPlaneBase.has_session

```python
@property
def has_session(self) -> bool: ...
```

### _ControlPlaneBase.set_session_token

```python
def set_session_token(self, token: str) -> None: ...
```

### _ControlPlaneBase.clear_session

```python
def clear_session(self) -> None: ...
```

### _ControlPlaneBase.call_client_url

```python
def call_client_url(self, call_client_path: str, ticket: str) -> str: ...
```

## EditorControlPlaneClient

### EditorControlPlaneClient.__init__

```python
def __init__(self, base_url: str, *, timeout: float=15.0, max_response_bytes: int=8 * 1024 * 1024, max_attachment_bytes: int=_DEFAULT_ATTACHMENT_LIMIT, allow_insecure_http: bool=False, transport: httpx.BaseTransport | None=None): ...
```

### EditorControlPlaneClient.setup_status

```python
def setup_status(self) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.setup_founder

```python
def setup_founder(self, setup_token: str, username: str, password: str, display_name: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.login

```python
def login(self, username: str, password: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.register

```python
def register(self, invitation: str, username: str, password: str, display_name: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.logout

```python
def logout(self) -> ForgeResponse[Any]: ...
```

### EditorControlPlaneClient.capabilities

```python
def capabilities(self) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.profile

```python
def profile(self) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.update_profile

```python
def update_profile(self, values: Mapping[str, str]) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.projects

```python
def projects(self) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.create_project

```python
def create_project(self, name: str, slug: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.documents

```python
def documents(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.document

```python
def document(self, project: str, document: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.save_document

```python
def save_document(self, project: str, document: str, content: str, expected_sha256: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.validate_project

```python
def validate_project(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.roles

```python
def roles(self) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.create_role

```python
def create_role(self, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.update_role

```python
def update_role(self, role_id: str, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.members

```python
def members(self) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.update_member

```python
def update_member(self, user_id: str, memberships: Sequence[Mapping[str, str]], *, active: bool=True) -> ForgeResponse[Any]: ...
```

### EditorControlPlaneClient.create_invitation

```python
def create_invitation(self, memberships: Sequence[Mapping[str, str]], *, expires_hours: int=24) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.areas

```python
def areas(self, project: str='*') -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.create_area

```python
def create_area(self, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.messages

```python
def messages(self, area_id: str, *, limit: int=100) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.post_message

```python
def post_message(self, area_id: str, body: str, *, announcement: bool=False) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.notes

```python
def notes(self, project: str='*') -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.create_note

```python
def create_note(self, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.database_catalog

```python
def database_catalog(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.database_rows

```python
def database_rows(self, project: str, alias: str, table: str, *, limit: int=100, offset: int=0) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.attachments

```python
def attachments(self, area_id: str, *, limit: int=100) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.upload_attachment

```python
def upload_attachment(self, area_id: str, source: str | os.PathLike[str]) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.download_attachment

```python
def download_attachment(self, attachment_id: str, target: str | os.PathLike[str]) -> ForgeResponse[Path]: ...
```

### EditorControlPlaneClient.start_call

```python
def start_call(self, area_id: str, *, mode: str='video') -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.call_ticket

```python
def call_ticket(self, call_id: str) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.audit

```python
def audit(self, *, project: str | None=None, limit: int=100) -> ForgeResponse[JsonObject]: ...
```

### EditorControlPlaneClient.close

```python
def close(self) -> None: ...
```

### EditorControlPlaneClient.__enter__

```python
def __enter__(self) -> EditorControlPlaneClient: ...
```

### EditorControlPlaneClient.__exit__

```python
def __exit__(self, *_args: Any) -> None: ...
```

## AsyncEditorControlPlaneClient

### AsyncEditorControlPlaneClient.__init__

```python
def __init__(self, base_url: str, *, timeout: float=15.0, max_response_bytes: int=8 * 1024 * 1024, max_attachment_bytes: int=_DEFAULT_ATTACHMENT_LIMIT, allow_insecure_http: bool=False, transport: httpx.AsyncBaseTransport | None=None): ...
```

### AsyncEditorControlPlaneClient.setup_status

```python
async def setup_status(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.setup_founder

```python
async def setup_founder(self, setup_token: str, username: str, password: str, display_name: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.login

```python
async def login(self, username: str, password: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.register

```python
async def register(self, invitation: str, username: str, password: str, display_name: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.logout

```python
async def logout(self) -> ForgeResponse[Any]: ...
```

### AsyncEditorControlPlaneClient.capabilities

```python
async def capabilities(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.profile

```python
async def profile(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.update_profile

```python
async def update_profile(self, values: Mapping[str, str]) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.projects

```python
async def projects(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.create_project

```python
async def create_project(self, name: str, slug: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.documents

```python
async def documents(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.document

```python
async def document(self, project: str, document: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.save_document

```python
async def save_document(self, project: str, document: str, content: str, expected_sha256: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.validate_project

```python
async def validate_project(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.roles

```python
async def roles(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.create_role

```python
async def create_role(self, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.update_role

```python
async def update_role(self, role_id: str, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.members

```python
async def members(self) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.update_member

```python
async def update_member(self, user_id: str, memberships: Sequence[Mapping[str, str]], *, active: bool=True) -> ForgeResponse[Any]: ...
```

### AsyncEditorControlPlaneClient.create_invitation

```python
async def create_invitation(self, memberships: Sequence[Mapping[str, str]], *, expires_hours: int=24) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.areas

```python
async def areas(self, project: str='*') -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.create_area

```python
async def create_area(self, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.messages

```python
async def messages(self, area_id: str, *, limit: int=100) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.post_message

```python
async def post_message(self, area_id: str, body: str, *, announcement: bool=False) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.notes

```python
async def notes(self, project: str='*') -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.create_note

```python
async def create_note(self, values: Mapping[str, Any]) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.database_catalog

```python
async def database_catalog(self, project: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.database_rows

```python
async def database_rows(self, project: str, alias: str, table: str, *, limit: int=100, offset: int=0) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.attachments

```python
async def attachments(self, area_id: str, *, limit: int=100) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.upload_attachment

```python
async def upload_attachment(self, area_id: str, source: str | os.PathLike[str]) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.download_attachment

```python
async def download_attachment(self, attachment_id: str, target: str | os.PathLike[str]) -> ForgeResponse[Path]: ...
```

### AsyncEditorControlPlaneClient.start_call

```python
async def start_call(self, area_id: str, *, mode: str='video') -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.call_ticket

```python
async def call_ticket(self, call_id: str) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.audit

```python
async def audit(self, *, project: str | None=None, limit: int=100) -> ForgeResponse[JsonObject]: ...
```

### AsyncEditorControlPlaneClient.aclose

```python
async def aclose(self) -> None: ...
```

### AsyncEditorControlPlaneClient.__aenter__

```python
async def __aenter__(self) -> AsyncEditorControlPlaneClient: ...
```

### AsyncEditorControlPlaneClient.__aexit__

```python
async def __aexit__(self, *_args: Any) -> None: ...
```


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`python-library/json_api_forge/control_plane.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/control_plane.py)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
