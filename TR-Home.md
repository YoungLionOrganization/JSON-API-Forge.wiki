# JSON API Forge Wiki

[English](EN-Home) · **Türkçe** · [Languages / Diller](Home)

> **Kapsam:** JSON API Forge 0.5.1 · **İnceleme:** 17 Eylül 2026 · **Dil:** Türkçe

**JSON ile API tanımla; gerektiğinde Python ile genişlet; masaüstü Editör ile yönet.**

Bu Türkçe Wiki; **sunucu (`main`)**, **Python SDK (`python-library`)**, **masaüstü Editör (`Editor`)** ve **25 örnek uygulama (`exampleApps`)** için kurulumdan işletmeye kadar rehber ve teknik referans sağlar.

| Başlamak istediğiniz yer | Okuma yolu |
|---|---|
| Projeyi ilk kez tanıyorum | [Ürünler](Baslangic-ve-Urunler) → [Mimari](Mimari) → [İlk API](Ilk-API) |
| Sunucu kuracağım | [Kurulum](Sunucu-Kurulumu) → [JSON yapısı](Proje-ve-JSON) → [CLI](CLI-Referansi) |
| Python uygulamamdan bağlanacağım | [SDK kurulumu](SDK-Kurulum) → [Sync/async](SDK-Sync-ve-Async) → [Retry](SDK-Retry-ve-Hatalar) |
| Editör kullanacağım | [Kurulum](Editor-Kurulum) → [Çalışma alanı](Editor-Calisma-Alani) → [Graph](Editor-Graph) |
| Ekip ile yönetim istiyorum | [Remote Editor ve ekip](Editor-Remote-ve-Ekip) → [Control-plane SDK](SDK-Control-Plane) |
| Üretime çıkacağım | [Kimlik](Kimlik-Dogrulama) → [Veri yetkileri](Yetki-Tenant-ve-Sahiplik) → [Dağıtım](Uretim-Dagitimi) |
| Bir alanın varsayılanını arıyorum | [Tam referans indeksi](Referans-Indeksi) |
| Sürüm yükseltiyorum | [Uyumluluk](Surum-ve-Uyumluluk) → [Wiki bakım haritası](Wiki-Bakimi) |

## Sunucu

[Veritabanı/migration](Veritabani-ve-Migrasyon) · [CRUD ve pagination](CRUD-ve-Sorgular) · [SQL RPC/idempotency](SQL-RPC-ve-Idempotency) · [Python hooks](Python-Hook-ve-Ozel-Endpoint) · [Veri kaynakları](Veri-Kaynaklari) · [MongoDB](MongoDB) · [Feature pack'ler](Feature-Packler)

[Cache](Cache-ve-Performans) · [Rate limit](Rate-Limit-ve-Koruma) · [Realtime](Realtime-ve-Webhook) · [Medya](Medya-ve-Dosyalar) · [Gözlemlenebilirlik](Gozlemlenebilirlik) · [Hot reload](Hot-Reload) · [cPanel](cPanel-Passenger)

## SDK ve Editör

[Cluster/bulk](SDK-Cluster-ve-Bulk) · [YoungLion/DDM](SDK-YoungLion-ve-DDM) · [Plugin API](Editor-Plugin) · [Qt Creator ve build](Editor-Derleme) · [25 örnek](Ornek-Uygulamalar)

## Bu Wiki'nin sürüm sözleşmesi

İçerik **v0.5.1** için, 17 Eylül 2026'da okunan dört dal commit'ine dayanır. Her teknik sayfa dayandığı dosyalara sabit commit bağlantısı verir. "Planlanan" bir özellik çalışır kabul edilmez; kod ile eski README arasındaki farklar açıkça belirtilir. Daha sonraki sürümlerin değişiklikleri [bakım haritasıyla](Wiki-Bakimi) izlenir.

JSON API Forge, kendi özel lisansına sahip **source-available** bir projedir. Kullanım, özel değişiklik, resmî dağıtım, katkı ve marka kuralları için [lisans sayfasını](Lisans-ve-Katki) okuyun.

**[Bütün sayfaları aç](Icindekiler)** · [Sorun giderme](Sorun-Giderme) · [Sık sorulanlar](Sinirlar-ve-SSS) · [Terimler](Sozluk) · [Kaynak depo](https://github.com/YoungLionOrganization/JSON-API-Forge)


## Kaynak ve doğrulama

Bu sayfa aşağıdaki sabit commitlerdeki davranışı açıklar. Yeni bir sürümde aynı davranışın sürdüğünü varsaymayın.

- [`main/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/README.md)
- [`python-library/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/README.md)
- [`Editor/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/a4b3bff9120442533da957621684f34a65fcf15a/README.md)
- [`exampleApps/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9c41f781449127c3c1ca39d41f90381c08a58abf/README.md)

---

[Wiki ana sayfa](TR-Home) · [Tüm sayfalar](Icindekiler) · [Sürüm ve bakım](Wiki-Bakimi)
