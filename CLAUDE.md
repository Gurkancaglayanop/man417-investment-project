# CLAUDE.md · MAN 417 projesi

> **Ajana:** Bu işin kapsamı küçük ve büyük ölçüde bitti. Sadece kullanıcının sana verdiği tek işi yap. Yeni iş, yeni slayt, yeni analiz önerme. "Puan için" kapsam büyütme: hoca kısa, sade, tutarlı bir hikâye istiyor; daha fazla analiz daha fazla puan değil. Emin değilsen dur ve sor.

Ekip lideri: Gürkan. **Bu dosya ile `odev-belgesi.docx` çelişirse bu dosya geçerli.**

## Kesin kurallar

1. **Karar alma.** Portföy, slayt kapsamı, hikâye ya da kural konusunda kullanıcının söylemediği bir kararı uygulama, öneri olarak bile dosyaya yazma. Önce sor.
2. **Portföy hiç değişmedi.** 1 Ekim 2026: ASML, SOXX, NLR, GRID, KOID, her biri %20 (₺1.000.000). Dönem boyunca (1 Ekim – 2 Aralık 2026) al-sat, rebalance, ağırlık değişikliği, nakde geçme, hedge yok. Tek karar HOLD. Başlangıç = bitiş. Başka portföy, "eski portföy" ya da değişim hikâyesi hiçbir yerde geçmez.
3. **Rakam uydurma.** Her rakamın kaynağı ve yayın tarihi olsun. Bulamazsan boş bırak, "doğrulanamadı" de.
4. **Look-ahead yok.** Aşağıdaki tabloya bak. Belirleyici olan verinin **yayın tarihi**, ait olduğu dönem değil.
5. **Veri kontrolü.** Her rakamı kullanmadan önce dört kontrol: doğru mu, kaynağı ve yayın tarihi ne, sunum/rapor/kaynak slaytıyla tutarlı mı, look-ahead'e uyuyor mu. Geçmeyen rakam kullanılmaz.
6. **Slayt 1–9 donduruldu** (`cover` … `asml-valuation`). Değiştirme. Sorun görürsen sadece kullanıcıya raporla.
7. **Slayt ekleme, silme, sıra değiştirme yok.** Slayt değişirse `konusma-metinleri/tek-parca.md` içindeki bölümü aynı işte güncellenir. Görsel numarası değişirse `sources` slaytı da.
8. **Rakam değişirse** `grep` ile her geçtiği yeri bul (slayt, `<aside>`, konuşma metni, `sources`, rapor) ve hepsini aynı işte güncelle.
9. **Git:** `git push` öncesi mutlaka sor.

## Analiz ile karar arasındaki bağ (yanlış anlama)

- Ödev "önce körü körüne kur, sonra analiz et" **demiyor**. Analiz kararı destekler (docx bölüm 1, 6, 7, 8).
- Bizde sıra şu: kazma-kürek tezi, ardından 30 Eylül'e kadar yayımlanmış veriyle analiz, sonra 1 Ekim alımı. Kuruluş analizleri alıştan önce bilinebilecek bilgiyle yapıldı.
- Sunumda portföy slaytı analizlerden önce gelir. Bu anlatım sırasıdır, karar sırası değil.
- ASML: temel analiz (slayt 8) "neden alınır" sorusunu cevaplar. Değerleme (slayt 9): F/K geçmiş kâra göre 58, 2026 tahminine göre ~45; büyümeye göre makul, ucuz değil. Bu yüzden tavsiye **HOLD = elimizdekini tut**. BUY yazılmaz, çünkü değerleme bunu desteklemiyor. Bu bir çelişki değil.
- ETF'ler: alım gerekçesi tez ve ETF'e uygun analizler (aşağıdaki tablo). Değerleme yok.

## Docx bir menü, hepsini yapmıyoruz

| Ödev bölümü | Bizde |
|---|---|
| Strateji, risk-getiri profili | Var (büyüme + agresif) |
| Makro: Türkiye ve ABD | Var, kısa: tek tablo, 30 Eylül verisi |
| Portföy kuruluşu | Var: 1 hisse + 4 ETF, eşit ağırlık |
| Temel analiz, değerleme | Sadece ASML (tek hisse) |
| Teknik analiz | Var: beş parça |
| Sabit getirili (tahvil) | Yok, portföyde tahvil yok |
| Emtia fiyatları | Yok |
| Karar günlüğü | Sadece HOLD satırları |
| Performans, risk ölçüleri | Var |
| BIST 100 + alternatifler | Var, TL bazında |
| Son makro değerlendirme | Var |
| En iyi / en kötü karar, son söz | Var |

"Yok" yazan bir bölümü kendiliğinden ekleme. Kullanıcı isterse ekle.

## Look-ahead: kullanılabilecek son bilgi

| Bölüm | Son yayın tarihi |
|---|---|
| Strateji, risk profili, makro, borsalar, portföy, ASML temel analiz ve değerleme | 30 Eylül 2026 |
| Karar günlüğü | Her satır kendi tarihi |
| Teknik analiz | Slaytta yazan tarih |
| Performans, kıyas, risk-getiri, son makro, en iyi/kötü, son söz | Dönem sonu (2 Aralık 2026 kapanışı) |

**Örnek:** TR işsizliği. Temmuz verisi (%8,1) 31 Ağustos'ta yayımlandı → makro slaytında kullanılır. Ağustos verisi Ekim'de yayımlandı → Ağustos'a ait olsa da kullanılamaz.

## ETF'lerde ne yapılır, ne yapılmaz

| Yapılabilir | Yapılamaz |
|---|---|
| İçerik, en büyük paylar | EPS, ROE, borç analizi |
| Sektör / ülke dağılımı | DCF, DDM |
| Gider oranı | İçsel değer |
| Getiri (USD ve TL), volatilite, beta | ETF için AL/SAT değerlemesi |
| Korelasyon, drawdown | |
| Teknik analiz | |

## İş bitince kullanıcıya

1. Ne değişti (dosya dosya, tek satır).
2. Hangi rakam hangi kaynaktan, yayın tarihiyle.
3. Neyi doğrulayamadın.

## Klasörler

- `sunum/project/`: Slides artifact (`deck.json`, `deck.css`, `slides/<id>.html`). Sıra `deck.json` → `order`. Yayın: GitHub Pages, https://gurkancaglayanop.github.io/man417-investment-project/ . `main`e push edilen her `sunum/project/` değişikliği `.github/workflows/pages.yml` ile ~1 dk içinde yayına girer; artifact'e yayınlama yok. `index.html` oynatıcıdır (← → gezinme, N notlar, F tam ekran, PDF); `<x-icon>`/`<x-shape>` öğelerini o çizer, yeni ikon adı eklenirse `ICONS` listesine de ekle.
- `konusma-metinleri/tek-parca.md`: Türkçe konuşma metni, her slayta bir bölüm, `deck.json` sırasıyla. Slayttaki `<aside>` bunun kısa hali.
- `rapor/`: Rapor (2.500–3.000 kelime, İngilizce, APA 7).
- `takım-arkadaslarına.md` (ana klasörde): ekip notu, slayt onay durumu, iş listesi.
- `dokumantasyon/`: `odev-belgesi.docx`, `veri/`.

## Üslup

- Slayt ve rapor İngilizce: C1 seviyesinde Türk lisans öğrencisinin sesi. Kısa cümle, bir cümle bir fikir. Buzzword yok (leverage, synergy, robust, landscape, unlock...). Her kod ve terim ilk geçtiğinde düz bir cümleyle açıklanır.
- **Sadelik:** Her slaytta bir grafik ya da tablo; bir bakışta okunur. Dinleyici analist değil, grup başına ~10 dakika.
- **Kaynaklar sonda.** Slayt altına kaynak satırı yok. Her görsel numaralı (Figure 1, Table 1...), kaynağı `sources` slaytında aynı numarayla.
- Ekip notları Türkçe: kısa, taranabilir.

## Veri

- `dokumantasyon/veri/fiyatlar.csv`: günlük kapanışlar, 30 Eyl – 2 Ara 2026 (beş parça, SPY, USD/TRY, EUR/TRY, BIST 100, altın, ABD 13 haftalık bono faizi). Kaynak: Yahoo Finance.
- `dokumantasyon/veri/portfoy_baslangic_v2.csv`: 1 Ekim alış fiyatları ve adetler. ₺1.000.000 / USD/TRY 49,1186 = $20.358,89.
