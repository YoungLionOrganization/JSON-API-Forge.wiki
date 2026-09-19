# Terimler sözlüğü

[English](EN-Glossary) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

| Terim | Bu projedeki anlamı |
|---|---|
| Runtime | JSON belgelerinden çalışan ASGI backend oluşturan sunucu |
| Project/app | `app/<Directory>` altındaki bağımsız config birimi |
| Slug | URL/kimlik için kısa proje tanımı |
| API prefix | Proje HTTP yollarının kökü |
| Manifest | App kimliği ve üst ayarları taşıyan belge |
| Fragment | Son yapılandırmaya birleşen numaralı JSON parçası |
| Resource | Tablo/collection ile CRUD politikalarının eşlenmesi |
| Operation/RPC | Önceden tanımlı, izinli SQL iş akışı |
| Principal | Kimliği çözülen çağıranın server tarafındaki temsili |
| Role/RBAC | Adlandırılmış permission kümeleriyle erişim modeli |
| Tenant | Veriyi müşteriye/organizasyona göre ayıran bağlam |
| Owner | Satırın principal subject'ine bağlı sahibi |
| Bootstrap | İlk kalıcı yetkiyi üretmek için geçici başlangıç credential'ı |
| Idempotency | Aynı iş komutunun güvenli tekrarını tanıma sözleşmesi |
| Fingerprint | İşlem girişlerinin canonical özeti |
| Replay | Daha önce tamamlanan işlemin saklı yanıtını döndürme |
| Cache namespace | Invalidation için ayrılmış veri anahtarı alanı |
| Stale | Belirli süre eski cache yanıtını kullanma |
| Backpressure | Tüketimden hızlı gelen işi sınırlama/geri çevirme |
| Liveness | Sürecin yaşıyor olması |
| Readiness | Trafik kabul etmeye yeterli bağımlılık/proje durumu |
| ASGI | Async web sunucusu/uygulama arayüzü |
| WSGI/Passenger | Conventional HTTP uyumluluk dağıtım yolu |
| JWKS | JWT imzası doğrulamada kullanılan public key seti |
| Control plane | Projeyi/ekibi yöneten ayrı API yüzeyi |
| Revision/SHA | Concurrent belge yazımında okunan içeriğin özeti |
| Graph | Editörün sürümlü operation tasarım metadata'sı |
| Plugin ABI | Native binary'nin Qt/compiler/platform uyumluluğu |
| Circuit breaker | Sorunlu endpoint'i geçici olarak seçimden daraltan client mekanizması |
| Rendezvous | Anahtar ve endpoint kimliğinden kararlı sıralama seçimi |
| Artifact | CI'ın ürettiği paket/dosya; her zaman yayımlanmış release değildir |
| Source-available | Kaynak görünür, kullanım/dağıtım hakları özel lisansla sınırlı |


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`main/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/README.md)
- [`python-library/json_api_forge/enterprise.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/json_api_forge/enterprise.py)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
