# Başlangıç: proje amacı ve ürünler

[English](EN-Getting-Started) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

JSON API Forge, tekrar eden backend işlerini numaralı JSON belgeleriyle tanımlamanızı sağlayan, FastAPI üzerinde çalışan bir sunucu sistemidir. Kaynak, CRUD politikaları, veritabanı bağlantıları, SQL işlemleri, kimlik doğrulama, cache ve olay kanalları açık yapılandırmalardır. İş kuralları JSON ile anlaşılır biçimde ifade edilemiyorsa Python hook kullanılır.

Amaç yeni bir backend geliştirme yolu oluşturmaktır: davranışı görünür tutmak, tekrarlanan altyapı kodunu azaltmak ve kendi altyapınızda çalıştırabilmek. JSON API Forge her iş kuralını kendiliğinden çözmez; veri modeli, yetki sınırları ve dağıtım kararları uygulamaya aittir.

## Hangi parçayı kullanmalıyım?

| Parça | Git dalı | İşlev | Tek başına backend çalıştırır mı? |
|---|---|---|---|
| Sunucu/runtime | `main` | FastAPI uygulaması, CLI, şemalar, veritabanı ve HTTP yüzeyleri | Evet; önce uygulama oluşturulur |
| Python SDK | `python-library` | Uzak sunucuya sync/async istek, cluster ve yönetim istemcileri | Hayır |
| Masaüstü Editör | `Editor` | C++20/Qt 6 ile JSON, görsel form ve graph düzenleme | Hayır; runtime ayrı çalışır |
| Örnek uygulamalar | `exampleApps` | 25 bağımsız yapılandırma projesi | `main` runtime ile |

Dal adları büyük/küçük harfe duyarlıdır: **`Editor`** kullanılır. Bu dallar birleştirilmesi beklenen geçici özellik dalları değildir. Her biri ayrı ürün dosyalarına ve CI iş akışına sahiptir; tam ağaçlarını birbirine merge etmeyin.

## Önerilen öğrenme sırası

1. [Sunucuyu kurun](Sunucu-Kurulumu), ardından [ilk API'yi oluşturun](Ilk-API).
2. [JSON birleştirme kurallarını](Proje-ve-JSON), [CRUD](CRUD-ve-Sorgular) ve [yetki modelini](Yetki-Tenant-ve-Sahiplik) öğrenin.
3. [Python SDK](SDK-Kurulum) veya [Editör](Editor-Kurulum) ile bağlanın.
4. Birden fazla SQL adımı için [RPC ve idempotency](SQL-RPC-ve-Idempotency), özel iş mantığı için [hook](Python-Hook-ve-Ozel-Endpoint) kullanın.
5. Canlıya geçerken [üretim dağıtımı](Uretim-Dagitimi), [gözlemlenebilirlik](Gozlemlenebilirlik) ve [bilinen sınırlar](Sinirlar-ve-SSS) sayfalarını uygulayın.

## Üç farklı sürüm kavramı

`0.5.1` framework/SDK/Editör sürümüdür. `app.json` içindeki `version`, sizin uygulamanızın sürümüdür. `/api/my-service/v1` içindeki `v1` ise HTTP sözleşmenizdir. Birinin artması diğerlerini kendiliğinden değiştirmez.

## Kaynak paylaşımı ve resmi dağıtım

Proje **source-available** modelindedir. Kaynak kodunun açık görünmesi, alternatif dağıtım hakkı vermez. Resmi dağıtım merkezi olarak yönetilir; ayrıntılar [Lisans ve katkı](Lisans-ve-Katki) sayfasındadır. Wiki kullanım kılavuzudur; lisansın yerine geçmez.


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`main/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/README.md)
- [`main/BRANCHES.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/BRANCHES.md)
- [`main/LICENSE`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/LICENSE)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
