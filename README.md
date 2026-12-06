# MAN 417 · Investment Management Final Project

**Picks and shovels for AI.** ₺1M portföy: ASML, SOXX, NLR, GRID, KOID, her biri %20. Dönem: 1 Ekim – 4 Aralık 2026.

Ekip: Gürkan Çağlayan, Berra Burat, Halil Akdeniz, İnci Karakoç, Buse Ormanlıoğlu.

## Klasörler

| Klasör | Ne var |
|---|---|
| `sunum/` | Sunumun kendisi (HTML slaytlar). Canlı hali (herkese açık): https://gurkancaglayanop.github.io/man417-investment-project/ |
| `konusma-metinleri/` | Sunumda okunacak metin. Şimdilik tek dosya (`tek-parca.md`), slayt sırasıyla. |
| `rapor/` | Yazılı rapor (2.500–3.000 kelime, İngilizce, APA 7). |
| `takım-arkadaslarına.md` | Ekip notu: onay durumu, iş listesi, AI için ilk mesaj. Önce bunu oku. |
| `dokumantasyon/` | Ödev belgesi, veri dosyaları (`veri/`). |

## Slayt sırası

Sıra `sunum/project/deck.json` içindeki `order` listesindedir. `konusma-metinleri/tek-parca.md` aynı sırayı izler, her slayta bir bölüm.

## Sunumu yerelde açmak

```bash
cd sunum/project && python3 -m http.server 8000
```

Sonra tarayıcıda http://localhost:8000 adresini aç.

Kısayollar: ← → slayt değiştir, **N** konuşma notları, **F** tam ekran, **PDF** butonu her slaytı bir sayfa olarak kaydeder. Linkin sonuna `#5` eklersen doğrudan 5. slayt açılır.

## Yayın

`main` dalına `sunum/project/` altında yapılan her push, GitHub Actions ile yaklaşık 1 dakika içinde canlı linke yansır. Sadece `sunum/project/` yayınlanır.
