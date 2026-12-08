# ZepDungeon

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Spigot%20%2F%20Paper-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-17%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Sunucular için seviyeli zindan bölgeleri oluşturmayı sağlayan zindan eklentisi. Anahtarla giriş kontrolü, bölge içi mob doğurma yönetimi, shard düşürme ekonomisi ve MythicMobs entegrasyonu içerir.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Seviyeli Zindan Bölgeleri:** Oyun içi bölge seçimiyle birden fazla katman ve zorluk seviyesinde zindan tanımlama.
- **Anahtar ve Shard Sistemi:** Zindanlara giriş için özel anahtar kontrolü ve zindan içi moblardan düşen shard ekonomisi.
- **MythicMobs ve Shopkeepers Uyumu:** Özel zindan yaratıkları için MythicMobs desteği ve takas/ödül kurgusu için Shopkeepers uyumu.
- **Oyun İçi Yönetim:** Zindan oluşturma, düzenleme, listeleme, silme ve eşya dağıtımı için tek merkezden yönetici komutları.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Spigot / Paper 1.20+ | Zorunlu |
| Java 17+ | Zorunlu |
| MythicMobs | Opsiyonel (özel zindan mobları için) |
| Shopkeepers | Opsiyonel (shard takas NPC'leri için) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/dungeon <edit\|create\|delete\|list\|reload>` | — | Zindan bölgelerini oluşturur ve yönetir | `dungeon.admin` |
| `/dungeonitem give <oyuncu> <shard\|key> [miktar\|level]` | — | Oyunculara zindan anahtarı veya shard verir | `dungeon.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `dungeon.admin` | Tüm zindan yönetim komutlarını kullanma | OP |
| `dungeon.bypass` | Anahtar olmadan tüm zindanlara girebilme | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
