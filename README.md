# MAN 417 · Investment Management Final Project

**Picks and shovels for AI.** ₺1M portföy: ASML, SOXX, NLR, GRID, KOID, her biri %20. Dönem: 1 Ekim – 4 Aralık 2026.

Ekip: Gürkan Çağlayan, Berra Burat, Halil Akdeniz, İnci Karakoç, Buse Ormanlıoğlu.

## Klasörler

| Klasör | Ne var |
|---|---|
| `sunum/` | Sunumun kendisi (HTML slaytlar). Canlı hali: https://claude.ai/artifact/UeRNk2fpezyLxhNzA5cQyD |
| `konusma-metinleri/` | Sunumda okunacak metinler. Her slayta bir dosya, adı slaytla aynı. |
| `rapor/` | Yazılı rapor (2.500–3.000 kelime, İngilizce, APA 7). |
| `dokumantasyon/` | Ödev belgesi, ekip notu, veri dosyaları (`veri/`). |

## Slayt sırası

Sıra `sunum/project/deck.json` içindeki `order` listesindedir. Konuşma metinleri aynı adı taşır:
`sunum/project/slides/risk.html` ↔ `konusma-metinleri/risk.md`.

## Sunumu yerelde açmak

```bash
cd sunum/project && python3 -m http.server 8000
```

Sonra tarayıcıda http://localhost:8000 adresini aç.
