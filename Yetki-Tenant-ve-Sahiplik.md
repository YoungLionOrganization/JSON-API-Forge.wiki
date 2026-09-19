# RBAC, tenant ve satır sahipliği

[English](EN-Authorization-Tenants-and-Ownership) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

Kimlik doğrulama çağıranın kim olduğunu, yetkilendirme hangi işlemi hangi veri üzerinde yapabileceğini belirler. Forge principal'ı kimlik türü, subject, roller, izinler ve isteğe bağlı tenant bilgisini taşır.

## Roller ve izinler

```json
{
  "roles": {
    "reader": {"permissions": ["notes.list", "notes.read"]},
    "writer": {"inherits": ["reader"], "permissions": ["notes.create", "notes.update"]}
  }
}
```

İzin adlarını iş sözleşmenizin parçası olarak sürümleyin. `notes.*` veya `*` geniş kapsamlıdır. Role inheritance geçişlidir; döngü ve bilinmeyen roller doğrulama konusu olur. Endpointin `permission` alanını boş bırakmak public yapmak için genel yöntem değildir; destekleyen endpoint türünde açık `public=true` gerekir.

## Satır politikası

Bir kaynakta `tenant_field` principal'ın tenant değerini, `owner_field` principal subject'ini kullanır. Örneğin:

```json
{
  "tenant_field": "tenant_id",
  "owner_field": "owner_id",
  "owner_actions": ["list", "read", "update", "delete"],
  "owner_bypass_permission": "notes.owner.bypass"
}
```

Bu bir resource'a eklenecek **parçadır**, tek başına tam resource değildir. İlgili kolonların şemada var olması gerekir. Tenant/owner/soft-delete alanlarını `writable_fields` listesinden çıkarın; istemcinin body içindeki `tenant_id` değerini yetki kaynağı kabul etmeyin.

Tenant alanı yapılandırılmışsa gerekli tenant bilgisi bulunmayan principal'ın erişimi engellenir. Owner ile tenant farklı soruları cevaplar: "hangi müşterinin verisi?" ve "hangi kimliğin kaydı?". İkisi birlikte kullanılabilir.

## SQL ve custom endpoint sınırı

Generic CRUD'un otomatik row politikası, sizin yazdığınız bütün SQL metinlerine veya hook koduna kendiliğinden eklenmez. RPC'de gerekiyorsa:

```json
{
  "sql": "UPDATE notes SET title = :title WHERE id = :id AND tenant_id = :tenant AND owner_id = :owner",
  "mode": "execute",
  "params": {
    "id": "$body.id", "title": "$body.title",
    "tenant": "$principal.tenant_id", "owner": "$principal.subject"
  },
  "require_rowcount_min": 1,
  "require_rowcount_max": 1
}
```

Bu statement örneği uygun tablo, giriş şeması ve operation izni gerektirir. Tenant/owner'ı body'den almak aynı güven sınırını sağlamaz.

## Test edilmesi gereken dört durum

1. İzinli principal kendi tenant ve kendi kaydını okuyup değiştirebilir.
2. Aynı role sahip başka tenant o satırı göremez.
3. Aynı tenant içindeki farklı owner beklenen kısıtlamaya tabidir.
4. Bypass izni sadece açıkça verilen kimlikte çalışır; cache sonucu farklı kullanıcıya taşınmaz.

Görünmeyen satırlar için 404, izin yetersizliğinde 403 gibi davranışları gerçek endpoint üzerinden test edin. Editör rol sistemi ayrı rank/kapsam modelidir; [ekip rehberi](Editor-Remote-ve-Ekip) ile karıştırmayın.


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`main/framework/security.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/framework/security.py)
- [`main/framework/crud.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/framework/crud.py)
- [`main/framework/mongo.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/framework/mongo.py)
- [`main/docs/29-Row-Ownership-and-Authorization.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/docs/29-Row-Ownership-and-Authorization.md)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
