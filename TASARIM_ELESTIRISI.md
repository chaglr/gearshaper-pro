# GearShaper Pro v6.3 — Arayüz eleştirisi (Apple HIG'e göre)

Kaynak: kullanıcının iPhone ekran görüntüleri (user_screens/) ve shots/v6_*. Ekran: 390 pt genişlik.
Öncelik sırasıyla (1 = en önemli).

## Yüksek öncelik

1. **Sabit (sticky) başlık alan çalıyor.** "GearShaper Pro DIN 1829 / Vargel çakısı · v6.3 / UYGUN DEĞİL" her sekmede
   ~95 pt'yi kalıcı olarak kaplıyor; tab bar ile birlikte 844 pt ekranın ~%25'i içerik dışı. iOS'ta doğru kalıp:
   sekme başına içerikle birlikte kayan **büyük başlık** (Large Title), kaydırınca beliren ince (44 pt) kompakt çubuk.
2. **Başlık hiyerarşisi yanlış.** En büyük yazı uygulama adı; kullanıcının hangi sekmede olduğu ise küçük, gri,
   büyük harfli bir bölüm etiketiyle anlatılıyor ("KİNEMATİK & İMALAT KAPILARI"). Sekme adı = büyük başlık olmalı.
3. **Form alanları hizasız ve çok yer kaplıyor.** Etiket üstte + 48 pt kutu + 12 pt boşluk = alan başına ~90 pt;
   iki sütunlu ızgarada "?" düğmeleri, birimler ve tek kalan alanlar (Delik dB, ha0 kutusu) farklı hizalara düşüyor.
   iOS Ayarlar tarzı **gruplu liste satırı** (etiket solda, değer + birim sağda, tek dikey değer çizgisi) alanı yarıya indirir
   ve tüm değerleri tek sütunda hizalar.
4. **Tasarım sekmesinde "bir bakışta" bilgisi dağınık.** Durum kartı, çakı, özet kutuları ve tablo ayrı ayrı kartlarda;
   bileme ömrü / kök farkı / sa0 gibi kritik sayılara ulaşmak için iki ekran kaydırmak gerekiyor. Durum + 4 ana metrik
   tek bir "özet" kartında, en üstte olmalı.
5. **Kapı kartları (Kontrol) çok hacimli.** Her kapı ~140 pt; iç içe kutular (kart > kutu > metin), kalın renkli sol kenar,
   "marj" kelimesinin her hücrede tekrarı. 8 kapının tamamını görmek için ~4 ekran kaydırma gerekiyor. Üstte genel
   bir sayım (Yeni 6/8 · Bilenmiş 6/8) yok.
6. **Simülasyonda tuval küçük kalıyor.** Sabit başlık + bölüm etiketi + kart dolgusu + segment + açıklama metni tuvali
   ekranın yarısına sıkıştırıyor; kaydırıcılar (yakınlaştırma/yuvarlanma) ekranın altında, kaydırmadan görünmüyor.

## Orta öncelik

7. **Tab bar simgeleri metin karakteri (⚙︎ ✓ ◎ ⚒︎ ▤).** Boyutları ve optik ağırlıkları farklı (Tasarım dişlisi küçük,
   Kart simgesi büyük); iOS'taki SF Symbols tutarlılığı yok. Tek çizgi kalınlığında SVG simgeler gerekli.
8. **Takımlar sekmesinde sıra yanlış.** Asıl iş (mevcut çakıların bu işe uygunluğu) en altta; her seferinde 8 alanlı
   "çakı ekle" formunu geçmek gerekiyor. Liste üstte, ekleme formu altta olmalı. Tool kartlarında 6 iç kutu + 5 düğme
   kalabalık.
9. **Düğme dili tutarsız.** Turuncu dolu, mavi kenarlı, gri kenarlı, kırmızı kenarlı düğmeler aynı ekranda karışık;
   iOS'ta tek bir birincil (filled) düğme, geri kalanı tinted/gray ya da liste satırı eylemi olmalı.
   "Kart" sekmesindeki 4 dev düğme (2×2, 50 pt) kartın kendisini aşağı itiyor.
10. **Ayarlar/yedek/eşikler "kart içinde form" olarak duruyor.** iOS kullanıcısı bunları Ayarlar uygulaması gibi
    gruplu liste olarak bekler (satır + sağda değer/ok). Sürüm ve "Güncelle" ayarlarda bir satır olmalı.
11. **Renk paleti iOS dışı.** Lacivert (#0b1120) zemin + çok sayıda kenarlık; iOS koyu modunda zemin siyah, hücreler
    #1c1c1e, kenarlık yerine ince ayırıcı çizgi kullanılır. Kenarlıklar ekranda görsel gürültü yaratıyor.

## Düşük öncelik

12. Açıklama metinleri (Otomatik çöz açıklaması, simülasyon notu) gövde boyutunda ve içerikle yarışıyor; iOS'ta grup
    altı dipnot (13 pt, ikincil renk) olmalı.
13. İmalat kartı (pre) satırları ekrandan taşıyor ve sağdan kesiliyor ("boşluk esasl", "taşlama ö").
14. Durum etiketleri (HATA/UYGUN) monospace + büyük harf; iOS'ta durum için renkli nokta/simge + sade metin daha okunur.
15. Tab bar altı: `padding-bottom: env(safe-area-inset-bottom)` doğru, ancak sabit 58 pt yükseklik iOS'un 49 pt
    standardından yüksek; ikon + etiket dikey ortalanması zayıf.

## Makinist için "bir bakışta" ihtiyaçlar
- Uygun mu? (durum) → hangi kapı neden kalmış? → çakı z0, da0 yeni/bilenmiş, x0 → bileme ömrü.
- Atölyede eldivenli parmak: 44 pt minimum hedef, büyük sayı fontu, yüksek kontrast, kaydırma yerine tek ekranda özet.
