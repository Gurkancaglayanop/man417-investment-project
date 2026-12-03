# CLAUDE.md · MAN 417 projesi

Bu repoda çalışan her AI ajanı önce bunu okur. Ekip lideri: Gürkan.

## Kesin kurallar

1. **Karar alma.** Portföy, slayt kapsamı, hikâye ya da kural konusunda kullanıcının söylemediği bir kararı uygulama, öneri olarak bile bir dosyaya yazma. Önce sor.
2. **Portföy 1 Ekim 2026'dan beri aynı:** ASML, SOXX, NLR, GRID, KOID, her biri %20. Başka bir başlangıç portföyü, değişim ya da "eski portföy" hikâyesi hiçbir yerde geçmez.
3. **Rakam uydurma.** Her rakamın kaynağı ve tarihi olsun. Bulamazsan boş bırak ve söyle.
4. **Look-ahead yok:** Kuruluş ve makro slaytlarında 30 Eylül 2026 sonrası bilgi kullanılmaz.
5. **Slayt ve konuşma metni paralel.** Bir slayt değişirse `konusma-metinleri/<aynı-ad>.md` aynı işte güncellenir. Slayt eklenir, silinir ya da sırası değişirse metin dosyası da eklenir, silinir, `deck.json` sırası ve README güncellenir.

## Klasörler

- `sunum/project/`: Slides artifact dosyaları (`deck.json`, `deck.css`, `slides/<id>.html`). Yayın adresi: https://claude.ai/artifact/UeRNk2fpezyLxhNzA5cQyD. Yayınlarken root `sunum/` olmalı (`deck.json` içindeki yol `project/deck.css`).
- `konusma-metinleri/`: Sunucuların okuyacağı metinler (Türkçe). Slayttaki `<aside>` notu bu dosyanın kısa halidir.
- `rapor/`: Rapor.
- `dokumantasyon/`: `odev-belgesi.docx` (ödevin temel belgesi, rubrik orada), `takım-arkadaslarına.md`, `veri/`.

## Üslup

- Slayt ve rapor İngilizce: C1 seviyesinde Türk lisans öğrencisinin sesi. Kısa cümle, bir cümle bir fikir. Buzzword yok (leverage, synergy, robust, landscape, unlock...). Her kod ve terim ilk geçtiğinde düz bir cümleyle açıklanır. Her slaytta bir grafik ya da tablo.
- Ekip notları Türkçe: olabildiğince kısa, taranabilir, duvar gibi metin yok.

## Veri

- `dokumantasyon/veri/fiyatlar.csv`: günlük kapanışlar, 30 Eyl – 2 Ara 2026 (beş parça, SPY, USD/TRY, EUR/TRY, BIST 100, altın, ABD 13 haftalık bono faizi). Kaynak: Yahoo Finance.
- `dokumantasyon/veri/portfoy_baslangic_v2.csv`: 1 Ekim alış fiyatları ve adetler. ₺1.000.000 / USD/TRY 49,1186 = $20.358,89.
