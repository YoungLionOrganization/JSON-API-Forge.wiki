# Messaging, social ve gaming feature pack’leri

[English](EN-Feature-Packs) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

Feature pack'ler tekrar kullanılan alan modellerini normal Forge resource tanımlarına genişletir. Ayrı çalışan microservice veya eksiksiz uygulama arayüzü değillerdir.

```json
{
  "features": {
    "messaging": {"enabled": true, "database": "primary", "table_prefix": "msg_"},
    "social": {"enabled": true, "database": "primary", "table_prefix": "social_"},
    "gaming": {"enabled": true, "database": "primary", "table_prefix": "game_"}
  }
}
```

Her pack `enabled`, `database`, `table_prefix` ve isteğe bağlı `tenant_field` alanlarıyla ayarlanır. Genişlemiş tablo/kaynak adlarını `forge routes`, schema ve [pack kodundan](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/framework/domain/packs.py) inceleyin; farklı pack'ler ve kendi kaynaklarınız arasında path/tablo çakışması yaratmayın.

Pack'i etkinleştirdikten sonra:

1. `forge validate` ve `forge doctor` çalıştırın.
2. Ortaya çıkan izinleri kullanıcılara minimum kapsamla verin.
3. Üretim veritabanı migration ve index politikasını hazırlayın.
4. Tenant kullanıyorsanız endpointleri en az iki tenant ile test edin.
5. Chat teslim garantileri, anti-cheat, moderasyon, ödeme veya oyun ekonomisi gibi alan kurallarını ayrıca tasarlayın.

Pack'in genişlemesi domain iş kurallarının doğrulandığı anlamına gelmez. Dayanıklı mesajlaşma için [realtime sınırlarını](Realtime-ve-Webhook), kontrollü ekonomiler için [RPC](SQL-RPC-ve-Idempotency) ve `GuildLedger` örneğini birlikte okuyun.


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`main/framework/domain/packs.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/framework/domain/packs.py)
- [`main/framework/config.py`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/framework/config.py)
- [`main/docs/06-Messaging-Social-Gaming.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/docs/06-Messaging-Social-Gaming.md)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
