# NOTLAR: oturumlar arası hafıza

> **ÖNCE `CLAUDE.md` dosyasını oku** (kullanıcı kuralları, haftalık akış, zamanlanmış görevler, oturum uyarısı).
> Bu dosya detay: deney sonuçları, kullanıcı notları, kararlar. Kurallar `CLAUDE.md` ve aşağıdaki 'Kurallar' bölümünde.

Bu dosya, yeni bir oturumda "hangi dersleri öğrendik" sorusunun tek cevabıdır. Her hafta raporun ardından
güncellenir. Kural: **100 maçtan az örnekten sonuç çıkarma.** Bir ders eklerken kaç maça dayandığını yaz.

## Kurulu sistem
- Model: Dixon-Coles + Elo (%50/%50), son 4 yıl, yarı ömür 250 gün. Kod: `src/model.py`, `src/elo.py`.
- Veri: football-data.co.uk CSV (skor, oran). Transfermarkt: sakatlık/ceza/kadro değeri (kullanıcının PC'sinde çalışır).
- Defter: `predictions/ledger.csv`. Komutlar `src/ledger.py` (add / settle / report / errors).
- Haftalık rapor: `reports/weekly_<tarih>.md`.

## Backtest'ten bilinenler (2024-08 sonrası, ~7000 maç, güvenilir)
- Model 9 ligin hepsinde bahisçinin gerisinde (RPS farkı +0.005..+0.011, Süper Lig en büyük).
- Elo karışımı küçük ama tutarlı iyileşme verdi. Terfi eden takım cezası ve takıma özel ev avantajı işe yaramadı.
- Şut verisi (xG proxy) iyileştirme vermedi. `reg` 0.5-5 arası sonucu neredeyse değiştirmedi.
- Model güçlü takımları, özellikle deplasmandakileri, hafife alıyor (9 ligde de). Piyasa da bir miktar.
- Yeni terfi eden takımlarda (örn. Amedspor, Çorum) veri çok az (10 maç): belirsizlik büyük.

## Deney sonuçları: piyasa karşısında model ve sakatlık (2026-11-06, ~2700 test maçı, güvenilir)
Veri: 9 lig, fit 2024-08→2025-06, test 2025-07→2026-06, test RPS (düşük iyi).
- **Model, piyasanın üstüne bilgi eklemiyor.** Logloss'a göre en iyi karışımda model payı %0 (hem kapanış hem açılış oranına karşı).
  Test RPS: piyasa 0.1946-0.1952, model 0.2001-0.2007. Karışım = piyasa.
- **Açılış oranı ≈ kapanış oranı** (0.1948 vs 0.1946): piyasa ilk günden neredeyse "doğru". Tahmin günler önce yazılsa bile açılış oranı yeterli.
- **'Eksik oyuncu değeri' (kadroda olmayan değerli oyuncular) tahmini iyileştirmedi.** Katsayı beklenen yönde (+0.3..0.7)
  ama test RPS farkı ~+0.0001 (%95 aralık sıfırı kapsıyor), hem model hem piyasa üstünde. Ölçüm kadro dışını (rotasyon dahil)
  sayar, gerçek sakatlığı ayırmaz; yani 'sakatlık etkisiz' demek için KESİN kanıt değil, ama iyileşme göstermedi.
- Sonuç: sakatlığa göre elle yaptığım olasılık ayarları **kanıtsız**. Defterde ayrıca izleniyor (ilk tahmin ve revize ayrı).

### Yeni özellikler, MODEL üstünde (aynı test)
- **Takım değeri oranı** (log, aktif kadro piyasa değeri toplamı): model test RPS 0.2007 → 0.2001 (fark -0.0007, %95 [-0.0016, +0.0002]).
  Yön doğru, etki küçük ve istatistiksel olarak kesin değil. Canlı hatta DENEYSEL olarak eklendi (`model_değer_ayarlı`, beta=0.098).
- **Yorgunluk (son maça kaç gün, tüm turnuvalar):** etki yok (beta ≈ -0.01, RPS değişmedi). Eklenmedi.

### xG (beklenen gol) araştırması
- FootyStats maç CSV'si (Premier Lig 2018/19, 380 maç) incelendi: xG var, ama indirme ÜCRETLİ, çoklu sezon/lig alınamıyor.
- Tek sezon testi (330 maç): geçmiş 8 maç xG farkı ile sonraki maç gol farkı korelasyonu 0.456; gol farkı 0.458, isabetli şut 0.456. xG daha iyi değil.
- FBref Ocak 2026'da xG verilerini kaldırdı. Understat Süper Lig'i kapsamıyor (üçüncü taraf bilgi). Ücretsiz toplu Süper Lig xG verisi bulunamadı.
- Karar: xG için ödeme yapılmıyor. İsteğe bağlı: FotMob/Statz.ai'dan elle bakılıp 'risk notu' olarak kullanılır, olasılığa katılmaz.
- Not: FootyStats CSV'sinin her satırı tek tırnak içinde (bozuk biçim). Ayrıştırma: önce satırı csv ile oku, sonra içindeki tek alanı tekrar ayrıştır.

### İleride satın alma adayı ücretli kaynaklar (kullanıcı: "aklımızda kalsın, zamanla en uygununu alırız")
Adaylar: **FootyStats** ve **API-Football**. Henüz hiçbiri alınmadı. Fiyat/plan bilgisi doğrulanmadı, karar anında resmi sitelerden kontrol edilecek.
- **FootyStats** (ücretli): maç bazlı CSV (xG, şut, topa sahip olma, korner, kart, hakem, oranlar, 1X2/ÜST/KG), lig ve sezon başına indirme.
  Faydası: geçmiş çoklu sezon xG ile xG'nin tahmini iyileştirip iyileştirmediğini TEST etmeyi sağlar. Dosya biçimi bozuk (satır tek tırnakta), ayrıştırma notu yukarıda.
- **API-Football** (ücretsiz plan işe yaramadı; ücretli plan gerekir): güncel sezon, sakatlık/ceza, ilk 11, fikstür, API ile otomasyon.
  Faydası: bugün elle ve kullanıcının PC'sinden çektiğimiz Transfermarkt bilgisini otomatikleştirir. Hesap geçmişte askıya alınmıştı (sebep bilinmiyor).
- **Ne zaman karar verilir:** defterde 10+ hafta (100+ geçerli maç) birikince. Soru: tahminlerim hangi tür maçta yanlış, eksik olan bilgi xG mi, sakatlık/ilk 11 mi?
  Hangisi eksikse o kaynak alınır. İki bilgi de şu an KANITSIZ (xG tek sezon testte gollerden iyi çıkmadı, eksik oyuncu değeri iyileştirmedi).
- Ücretsiz alternatif (elle, olasılığa katmadan risk notu): FotMob ve Statz.ai takım xG sayfaları.

### FotMob xG hattı (kuruldu, 2026-11-06)
- `src/fotmob_stats.py`: tarihli anlık görüntü + `data/fotmob/history.csv` (uzun biçim). Süper Lig (lig 71, sezon 42167) aktif.
- Diğer ligler için FotMob istatistik sayfası adresi `--add-url` ile eklenir (adreste lig ve sezon kimliği var).
- 'sub_value': xG için GERÇEK gol, yenilen xG için yenilen gol, xG farkı için gol farkı (CSV ile doğrulandı).
- Kullanım: olasılığa katılmaz, `fotmob_xg_notu` olarak risk notu. 10+ hafta birikince defterde faydasına bakılacak.
- Şans göstergesi: (attığı gol - xG). Örn. 6 Kasım 2026: Çorum +8.0 (xG 13.0, gol 21), Konyaspor -5.6, Eyüpspor -5.0. Büyük pozitif şans sürdürülemez olabilir.

### FotMob haber ve takım sayfası (2026-11-06 incelendi)
- `src/fotmob_news.py`: genel haber akışı (www.fotmob.com/api/worldnews, 20 haber/sayfa, İngilizce). Takım filtresi yok, ad aliaslarıyla biz filtreliyoruz.
  Avrupa büyük takımları için iyi (muhtemel 11, hoca açıklaması, sakatlık süresi), **Süper Lig kapsamı zayıf** (Galatasaray son ~2 günde 0 haber).
  Türk kulüpleri için web araması ya da kullanıcı notu gerekir.
- FotMob takım sayfası: kadro, form, sıradaki maç, transferler, hoca geçmişi var. **Sakat/cezalı alanı güvenilmez** (son maç kadrosuna göre, eski):
  Osimhen sakatlığı FotMob'da yoktu, Transfermarkt'ta vardı. Sakatlık kaynağı Transfermarkt olarak kalır.
- Haberler olasılığa katılmaz, `haber_basliklari` olarak risk notu.

## Kullanıcıdan gelen yerel bilgiler (doğrulanmamış, kullanıcı bildirdi)
Biçim: tarih | takım | bilgi | tahmine etkisi. Haber/teknik direktör/motivasyon gibi benim erişemediğim bilgiler buraya yazılır.
- 2026-11-07 | Fenerbahçe | Teknik direktör değişti, Emre Belözoğlu geldi | Etkisi bilinmiyor. Yeni hoca etkisini geçmiş veride test etmedik. İlk maçı Çorum - Fenerbahçe (8 Kasım). Model hoca değişikliğini bilmez: son 4 yıllık güce bakar.
- 2026-11-07 | Atlético Madrid - Barcelona | Kullanıcı görüşü (futbol bilgisiyle): (1) Atlético kazanırsa liderliğe oturur, moral/motivasyon faktörü. (2) Atlético 5/5 formda. (3) Barça daha atak oynuyor, xG üstünlüğü mantıklı. (4) Barça uzun süredir aralıksız oynuyor, Rodri ve Olmo gibi kilit oyuncular yok (TM: Olmo 21 Ekim'den, Rodri 3 Kasım'dan beri sakat). (5) Barça favori ama ÇOK GÜÇLÜ değil, sakatlıklar endişe verici. (6) Simeone bu maçı almak isteyecek. Karar: tahmin %40'ta KALSIN (benim görüşüm %45 civarıydı; defter hangimizin haklı olduğunu gösterecek).
- 2026-11-08 | Fenerbahçe | Kullanıcı: Fener 3 gün önce Liverpool'u yendi, moral/motivasyon faktörü. Doğrulandı: 4 Kasım 2026, Şampiyonlar Ligi, Fener 3-2 Liverpool (Kadıköy). Çorum maçı 8 Kasım = 4 gün sonra (Çorum 8 gün dinlendi). | Etki iki yönlü (moral yukarı, yorgunluk/rotasyon aşağı); test edilmedi, olasılığa elle katılmadı. EKSİK: paketteki `takvim` Avrupa/kupa maçlarını görmüyor, yanlış '8 gün' dedi.
  Gelecekte denenecek fikirler: mevkiye göre sakatlık (eksik savunmacı sayısı -> yenilen gol), 'lider/zirve maçı motivasyonu', bu sezon verisine (xG) daha çok ağırlık.

## Karar: sakatlık formülü ve hava (2026-11-08)
- Kullanıcı itirazı: sakat oyuncu veri, neden katmıyorsun. Cevap: elle ayarlıyordum (tutarsız); testte kaba ölçümle fayda çıkmamıştı.
  Karar: sabit formül (`injury_tilt`), mevki ağırlıklı, deftere ayrı kolon (`inj_p*`). Test: 100+ maç sonra. Mevki testi (geçmiş veri) ileride.
- Hava: web aramasıyla maç günü bakılır, gerekçede risk notu. Etki küçük beklenir (yağmur/rüzgar/soğuk -> az gol).

## Kullanıcının bildirdiği sonuçlar (CSV gelene kadar; Salı settle sırasında CSV ile doğrula)
- 2026-11-07 | Göztepe 1-2 Başakşehir (kullanıcı bildirdi). Tahminim: 1 (%48, Düşük), çifte şans 1X: İKİSİ DE TUTMADI. Defterde henüz sonuçlanmadı (CSV bekleniyor).

- 2026-11-07 sonuçları (ESPN, sports-skills; CSV gelince Salı settle ile doğrula): Eyüpspor 0-2 Kocaelispor, Samsunspor 1-0 Konyaspor, Galatasaray 4-3 Amedspor, Göztepe 1-2 Başakşehir, Stuttgart 1-0 Bremen, Valencia 0-3 Real Madrid. Yön: 5/6 doğru (sadece Göztepe yanlış). n=6, sonuç çıkarılmaz.

- 2026-11-08 | Napoli 1-1 Lazio (kullanıcı bildirdi). Tahmin 2 (Lazio) Düşük: yön TUTMADI, skor 1-1 TUTTU. X2 çifte şans tuttu. Kupon tercihi tek 2 @2.59 tutmadı. Varsayımsal 5 tekli bahiste bu bacak −100$. Kombine (43.6) bu maçta bozuldu. 5'li çifte şans kuponunda Napoli X2 bacağı tuttu.

- 2026-11-08 sonuçları (ESPN, hepsi bitti; Salı CSV ile doğrula): 34 maç (7-8 Kasım). Yön 25/34 (%73), çifte şans 30/34 (%88). 8 Kasım: yön 20/28, çifte şans 25/28; 5'li çifte şans kuponu TUTTU (oran 3.23); tekli 5 bahis net +135$ (Napoli ve Fiorentina kaybetti); 43.6'lık kombine tutmadı. Kayıp yönlerin 5'i beraberlikti (Napoli, Man Utd 4-4, Celta 0-0, Fiorentina 2-2, Le Mans 1-1). n=34, sonuç çıkarılmaz.

- 2026-11-15 | Milli maç sonuçları (UEFA; 15 Kas skorları yalnız Wikipedia, DOĞRULANMADI): Bulgaristan 0-5 İzlanda, Lihtenştayn 0-1 Azerbaycan, Lüksemburg 0-1 Estonya, Slovakya 2-2 Faroe, Gürcistan 0-2 Macaristan, Norveç 3-1 Galler, Portekiz 1-4 Danimarka, Fransa 2-1 Türkiye*, Belçika 4-1 İtalya*, Hırvatistan 2-1 Çekya*, İspanya 2-3 İngiltere*. Ayrıca 12 Kas: Türkiye 1-2 Belçika, İtalya 3-1 Fransa, Çekya 0-2 İspanya, İngiltere 2-1 Hırvatistan; 13 Kas: Hollanda 7-0 Yunanistan, Sırbistan 1-3 Almanya, İskoçya 2-1 K.Makedonya, Slovenya 0-0 İsviçre. n=11: yön 5/11, oynanacak seçim 6/11; Yüksek 2/3 (Slovakya-Faroe 2-2 kaçtı), Orta 3/4, Düşük 0/4 yön. 5 geçici tahmin REVİZE EDİLMEDİ (12 Kas akşamı sonuçlarına rağmen). Sonuç çıkarılmaz (n=11, modelsiz).

- 2026-11-22 | 21-22 Kasım sonuçları (ESPN, hızlı bakış; resmi CSV gelince `ledger.py settle` ile doğrula): 35 maç bitti, yön 23/35 (%66), çifte şans (Yüksek'te tek) 31/35 (%89). Yüksek güven 5/6 (Amedspor 0-2 Rizespor kaçtı; Paris FC-Angers canlıydı 4-0; Trabzon-Eyüp oynanmadı). 12 yanlış yönün 8'i beraberlik (Kocaeli-Fener 2-2, Newcastle-Arsenal 2-2, Villa-Sunderland 0-0, Sevilla-Betis 1-1, Lens-Toulouse 1-1, Schalke-Stuttgart 0-0, Man City-Fulham 1-1, Monaco-Auxerre 1-1). Büyük sürprizler: Chelsea 1-4 Leeds, Amed 0-2 Rize, Parma 1-5 Roma, Union 1-5 Leipzig. Tarama aracı: `tools/rapor/sonuc_tablo.py`. n<100 (kümülatif ~82 kulüp maçı), sonuç çıkarılmaz.

## Bekleyen işler (12 Kasım 2026 itibarıyla; ayrıntı docs/DEVIR_TESLIM.md bölüm 12)
1. Zamanlanmış görevleri (Salı 08:47 rapor, Perşembe 09:41 FotMob) yeni oturuma yeniden kur: `docs/zamanlanmis_gorevler.md`. (Eski oturumda ikisi de çalıştı: 10 ve 12 Kasım.)
2. Milli maç tahminlerinin 5 geçici satırını revize et, sonuçları `predictions/milli_2026-11-13.csv` hg/ag'a yaz, `src/milli_report.py` çalıştır.
3. 8 Kasım kupon değerlendirmesi YAPILDI (Pazartesi/Salı yerine pazar-pazartesi, PDF'lerle). Salı görevi resmi sayıları işledi (n=47).
4. 50 maçlık ek liste beklemede; ücretli kaynak kararı 100+ geçerli maçta (şu an 47).
5. Fikir listesi (onay yok): mevki testi, zirve maçı motivasyonu, hoca değişikliği, favori hafife alma düzeltmesi, rapor eşit-olasılık hatası, milli_pack mevki desteği, 5'li çifte şans kuponunu deftere yaz, `EU_COMPS` kapsamını genişlet (Milan Perşembe maçı görünmedi).

## Canlı defterden dersler (güncellenecek)
**26 Kasım 2026 itibarıyla (n=96 geçerli kulüp maçı, 100'ün altında: SONUÇ ÇIKARILMAZ, sadece sayılar):**
- İsabet: ben %67, piyasa %65, model %64. RPS: ben 0.1808, piyasa 0.1682, model 0.1797. Çifte şans %85 (n=81, beklenen %74).
- Güven: Yüksek 14/15 (%93), Orta %70 (n=44), Düşük %51 (n=37). Lige göre T1 %82 (n=17), SP1 %71, D1 %90, I1 %67, F1 %38 (n=13).
- Piyasadan >=8 puan ayrıştığım 46 maçta RPS ben 0.1678, piyasa 0.1447 (piyasa daha iyi). Piyasaya yakın 50 maçta 0.1928 vs 0.1897.
- Yalnız 21-23 Kasım haftası (n=49): isabet %65, RPS ben 0.1790, piyasa 0.1754, model 0.1804. **Sakat/ceza formülü (n=47) RPS 0.1881: benim ve modelin ikisinden de kötü.** Formülün işe yaradığına dair kanıt yok, n küçük, gürültü payı büyük. 100+ maçta yeniden bak, gerekirse gamma düşür ya da kaldır.
- Büyük sürprizler: Atalanta 4-4 Inter, Marseille 2-3 Le Mans, Chelsea 1-4 Leeds, Amedspor 0-2 Rizespor (Yüksek), Man United 4-4 Villa.
- **1 Aralık 2026 (Salı görevi):** yeni sonuç yok; defterde 98 kayıt, 96 geçerli, bekleyen 0, sayılar 26 Kasım ile aynı. 28-30 Kasım hafta sonu için tahmin yazılmadı (kullanıcı liste vermedi), bu yüzden işlenecek maç yok.
- **8 Aralık 2026 (Salı görevi):** yeni sonuç yok; defterde 98 kayıt, 96 geçerli, bekleyen 0, sayılar değişmedi (kullanıcı 23 Kasım'dan beri kulüp maç listesi vermedi; 8-9 Aralık CL tahminleri `predictions/cl_2026-12-08.csv` ayrı dosyada). CSV'ler yenilendi.
- **8 Aralık 2026 gecesi CL (ESPN skorları, 9 maç, elle tahmin, ayrı dosya):** yön 3/9, oynanacak seçim 7/9. Sonuçlar: Viking 3-2 Feyenoord, Villarreal 4-2 Sabah, AEK 3-3 Galatasaray, Roma 0-0 Sporting, Aston Villa 1-1 PSG, Barcelona 2-1 City, **Bayern 3-5 Slavia (Yüksek %80 kaçtı)**, United 1-1 Leipzig, Napoli 2-1 Brugge. 4 beraberlik. Çarşamba 9 maç bekliyor. n=9, sonuç çıkarılmaz.
- **8-9 Aralık CL, 18/18 maç bitti (ESPN skorları, elle tahmin, ayrı dosya `predictions/cl_2026-12-08.csv`):** yön 6/18, oynanacak seçim 13/18, 7 beraberlik (%39). Güvene göre yön: Yüksek 2/3, Orta 1/5, Düşük 3/10. Çarşamba: Betis 0-0 Como, Slovan 0-3 Shakhtar, Arsenal 2-4 Real, Dortmund 2-1 Inter, LASK 2-2 Fener, Lens 4-0 Bodø, Liverpool 1-2 Porto, PSV 1-1 Atlético, Stuttgart 0-1 Lille. Derse dönüşen: son maç haftasında beraberlik oranı yüksek (beklenenden çok), Orta güvenli ev sahibi tahminleri tutmadı (Liverpool, Stuttgart). n=18, modelsiz, sonuç çıkarılmaz.
- **15 Aralık 2026 (Salı görevi):** yeni sonuç yok; 98 kayıt, 96 geçerli, bekleyen 0, sayılar değişmedi. 11 Aralık Toto bülteni (15 maç) için hazırlık yapıldı (`matches_2026-12-11_toto.txt`) ama kullanıcıdan TM çıktısı gelmedi, tahmin yazılmadı/deftere girmedi.
- **20 Aralık 2026, Toto 18-21 Aralık (TM'siz hızlı tahmin, deftere GİRMEDİ, ESPN skorları, 14/15 bitti, Trabzon-Kocaeli 21 Aralık):** yön 7/14, çifte şans/oynanan seçim 10/14. Yüksek 0/2 (Başakşehir 1-1 Erzurum, GS 1-1 Alanya), Orta 6/8, Düşük 1/4. 5 beraberlik (%36). Ana hatalar: dip takımlar (son 5'te 0-1 puan) 3/4'ünde puan aldı; Leipzig 2-0 Dortmund, Roma 0-3 Juve. Not: defterde (n=96) beraberlik oranı %19 ve benim ort. pD %25: beraberliği genel olarak hafife almıyorum; CL (%39) ve bu Toto (%36) küçük örnek. n<100, sonuç çıkarılmaz.
- **22 Aralık 2026 (Salı görevi):** yeni sonuç yok; 98 kayıt, 96 geçerli, bekleyen 0, sayılar değişmedi (deftere 23 Kasım'dan beri tahmin girilmedi; 18-21 Aralık Toto tahminleri deftere girmedi, ayrı notta).
- Eski satırlar (12 Kasım, n=47) aşağıda:
**12 Kasım 2026 itibarıyla (n=47 geçerli maç, 6-8 Kasım; 100'ün altında: SONUÇ ÇIKARILMAZ, sadece sayılar):**
- İsabet: ben %68, piyasa %70, model %68. RPS: ben 0.1827, piyasa 0.1606, model 0.1790.
- Çifte şans (Orta/Düşük, n=40): isabet %82, beklenen %72. Güven: Yüksek 7/7, Orta %77 (n=22), Düşük %44 (n=18).
- Kağıt üstü: 28 kupon tercihi 23 tuttu, net +2.71 birim; 5 tekli bahis net +135$; 5'li çifte şans kuponu tuttu (3.23); 43.6'lık kombine tutmadı.
- 15 yanlış yönün 8'i beraberlik. Piyasadan >=8 puan ayrıştığım 22 maçta RPS'im piyasadan belirgin kötü (0.171 vs 0.135): izlenecek.
- Teknik not: olasılıklar eşitse (Rennes-Lille .36/.28/.36) rapor 'tahmin 1' sayıyor, oysa pick 2 idi ve tuttu; isabet 1 maç eksik görünüyor.

## Oranlı bahis analizi (8-9 Kasım 2026, kullanıcının oranlı PDF'leri)
- Kullanıcının bülteninde 1X2 payı ~%15-18 (ör. 1.07/6.52/10.65 toplam ters oran 1.18). Pinnacle ~%2-3. Hangi site olduğu bilinmiyor (kullanıcıya soruldu, cevap gelmedi).
- Çifte şans oranları 1.05-1.30 (favori tarafta 1.0'ın altına bile inebilir; bazı maçlarda kapalı '-'); payı tekliden büyük → 'güvenmiyorsan çifte şans' kuralı ödemede değersiz, ama kullanıcının kuralı olarak tahmin kayıtlarında KALDI.
- Beklenen getiri: tekli −%7..−%25, 5'li kombine −%45..−%50. Kendi olasılığımı piyasaya karıştırıp EV'yi maksimize edince underdog seçiliyor (model favori hafife alıyor) → güvenilmez.
- Kâğıt üstü sonuçlar: 28 tercih 23 tuttu (+2.71 birim), 5 tekli bahis +135$, 5'li çifte şans kuponu tuttu (3.23), 43.6'lık kombine tutmadı. Tek haftalık şans payı büyük; sonuç çıkarılmaz.
- Kullanıcının hedefi 'tüm kuponlar tutsun' denince itiraz edildi: gerçekçi hedef hatayı azaltmak ve güveni doğru kurmak (%70 dediğim 10'da 7).

## Araçlar ve beceriler (8-12 Kasım 2026)
- `sports-skills` (pip): ESPN skor/fikstür, Avrupa maçı kontrolü. `football-data` becerisi repoda (`.agents/skills`), `betting` kaldırıldı. Kullanıcı: bu proje dışındaki uygulama/becerilerle işin yok.
- PDF/JPEG betikleri `tools/rapor/`. Milli maç araçları `src/milli_pack.py`, `src/milli_report.py`.
- wttr.in hava (web-fetch agent), UEFA/Wikipedia milli sonuçlar (web-fetch agent). Hakem/ilk 11 web aramasıyla çoğu zaman bulunamadı.

## Milli maçlar (12 Kasım 2026)
- Kapsam dışı sistem: model/oran/ESPN verisi yok. 15 maç elle tahmin (`predictions/milli_2026-11-13.csv`), TM özeti `data/milli_tm_2026-11-12.csv`. Kulüp defterine KARIŞTIRMA.
- Bilgi: Macaristan'da Szoboszlai yok (kadro değerinin %51'i), Sırbistan %11, Danimarka %9, İskoçya %8 eksik. Türkiye A1'de 0 puan (11 yedi). Ayrıntı ve tablolar: `docs/DEVIR_TESLIM.md` bölüm 9.

## Kurallar
- Tahmin maç başlamadan kaydedilir. Başlamış maçın tahmini 'late' sayılır.
- Piyasadan >=8 puan ayrıştığımda nedenini yaz; güçlü takım maçlarında piyasaya yaklaş (model hafife alıyor).
- **Kullanıcının kararı (6 Kasım 2026): tahminleri BEN araştırıp kendi analizimle yazarım.** Bahisçi oranları sadece KARNE (kıyas) olarak kullanılır, tahmin oradan kopyalanmaz. 'Piyasa tabanlı' öneri geri çekildi.
- Amaç: bahisçiyi geçmek değil; kendi tahminimin kalitesini dürüstçe ölçmek ve zayıf yanları düzeltmek. Gerçek sonuçlar defterde piyasa ile kıyaslanır.
- **Kullanıcı kuralları (7 Kasım 2026):**
  1. **Güçlü tahmin (Yüksek güven) tek yazılır; çifte şans verilmez.** Kendini garantiye almak, ödemeyi aynı oranda düşürür ve bilgi katmaz.
  2. **'PAS' yok.** Düşük güvenli maçta da en güçlü tahmin yazılır (güven etiketiyle).
  3. **Çifte şans seçeneği kalır** (`python ledger.py dc`): Orta/Düşük güvenli maçlarda HER ZAMAN 'tahmin + beraberlik' (1X veya X2). Kullanıcı: 'favoriye güvenmiyorsan çifte şansı değerlendir', örnek Çorum-Fenerbahçe için X2. ('12' vermek tahmin yönünü bozduğu için bırakıldı.)
  4. Proje 'emekleme aşamasında'; kullanıcı şu an benim maç hakkındaki fikrimi merak ediyor, ileride yönü değiştirecek. Para/oran bazlı ölçüt şimdilik istenmedi (öneri: kağıt üstü getiri, onay bekliyor).
- **İlk 11 istenmez (kullanıcı, 7 Kasım 2026):** İlk 11 maçtan ~1 saat önce açıklanıyor, tahminler ondan önce yazılıyor.
  Tahminler SAKAT ve CEZALI durumuna göre güncellenir (Transfermarkt, `match_pack.py`). Kullanıcıdan 'ilk 11 çıkınca yaz' diye istekte bulunma.
  Hatırlatma: sakatlığa göre yaptığım ayarların faydası geçmiş testte kanıtlanmadı (NOTLAR'daki deney bölümü).
- Güven etiketleri: Yüksek (>=%60 ve piyasayla uyumlu), Orta, Düşük (yazı-tura).

## Denenip bırakılan veri kaynakları (ileride yeniden düşünülecek)
- **API-Football:** ücretsiz planda sadece 2022-2024 sezonları, güncel sezon kapalı. Hesap askıya alındı (sebep bilinmiyor).
  Güncel sezon + sakatlık/ilk 11 için ücretli plan gerekir. Fiyatı sitesinden kontrol et. Kullanıcı: "işimize yarayacağı zaman tekrar düşüneceğiz."
- **Bigballsdata:** Süper Lig kapsamında yok, futbolda sakatlık alanları boş döndü. Bırakıldı.
- **football-data.org:** Süper Lig büyük ihtimalle ücretsiz katmanda yok, sakatlık yok. Denenmedi.
- **Transfermarkt veri seti (dcaribou):** güncellemeler durmuş (Temmuz 2026), 2026/27 kadroları yok. Geriye dönük deney için uygun.
- **Transfermarkt'ın canlı sayfası:** kullanıcının kendi bilgisayarından çalışıyor (bulut ortamından kapalı).
  Sakatlık sayfasındaki tarihsiz satırların (3, 10, 0.30 gibi) kart uyarısı olduğu henüz DOĞRULANMADI.
