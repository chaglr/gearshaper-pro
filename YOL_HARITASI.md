# GearShaper Pro — Geliştirme Yol Haritası

Son güncelleme: 01.12.2026 (v7.5)

## 1. Öncelikli: Hesap motorunun doğrulanması

Referans test için gerekenler:
- Gerçek bir çakının imalat kartı veya etiketi: z0, da0, x0, varsa MdK, Wk0, αg0.
- İş parçası çizimi: da2, df2 toleransları ve x2'nin hangi kurala göre yazıldığı.

| # | Konu | Durum | Not |
|---|------|-------|-----|
| 1.1 | **x2 işaret kuralı** | Şüpheli, en kritik madde | Varsayılan "boşluk esaslı". Örnek işin verileri DIN kuralını gösteriyor. DIN ile da2 = 308 − 2·7·(1 − 0,385) = 299,39 mm, girilen 298,95 ile yakın. Boşluk esaslı ile 288,6 mm çıkıyor, uyuşmuyor. Doğrulanırsa varsayılanı DIN'e çevir. |
| 1.2 | DIN kuralında çözümün tarama sınırına dayanması | Araştırılacak | Uygun çözümler x0 ≈ −0,85…−1,05 ve ha0* = 1,15'te çıkıyor; 1,15 tarama aralığının alt sınırı. Bu bir formül hatasına ya da aşırı sıkı bir diş dibi (hr) koşuluna işaret edebilir. |
| 1.3 | **αg0 yanak profil açısı formülü** | Kaynakla kontrol edilecek | Koddaki: tan αg0 = tan α·cos γ − tan αk·sin γ → 24°29'. Yaygın formül: tan αg0 = tan α·(1 − tan γ·tan αk) → 24°48'. Aradaki ~19' fark taşlamada önemli. |
| 1.4 | Tahmini sabitler | Değiştirilecek | dFf0 = kök + 0,65·m; dNf2 = da2 + 0,3·m; uç kalınlığından 2·(q+Δpr) düşülmesi. Bunlar standarttan gelmiyor; gerçek trochoid ve kök yuvarlağı hesabı eklenmeli. |
| 1.5 | Trochoid boşluğu | Değiştirilecek | Basitleştirilmiş açı hesabı kullanılıyor. Yerine adım adım zarf (envelope) simülasyonu konmalı. |
| 1.6 | MdK / Wk0 | Dış kaynakla doğrulanacak | Formüller standart. Ama şu ana kadar yalnızca kodun kendi içinde tutarlı olduğu test edildi (x0 → ölçü → x0). |

### Referans test 1 — 30.11.2026 (Özgün Makina Da5-02, iç dişli Z55 m3 α30° x0; çakı z0 36)

| Kontrol | Gerçek değer | Uygulama | Sonuç |
|---|---|---|---|
| Çakı Wk0 (k=7) → x0 | x0 = 0,2597 (çakı programı) | 0,2597 | ✅ birebir |
| Çakı x0 = 0,2597 → Wk0 | 58,86 mm | 58,860 mm | ✅ birebir |
| İç dişli pim ölçüsü M1 (Ø5, x=0) | 158,063 mm (çizim) | 158,063 mm | ✅ birebir (bu formül uygulamada henüz yok) |
| Pim 158,51 ↔ kesilen df | not: df Ø170,04 | 169,84 mm | ⚠️ 0,20 mm (çapta) fark — notların anlamı netleşmeli |
| ha0* | 0,740 (da0 114) | çözücü 1,15–1,50 arasında arıyor | ❌ tarama aralığı dar — gerçek çakı aralığın dışında |

Yeni yapılacaklar:
- [ ] Çözücüde ha0* aralığını ~0,6–1,5'e genişlet (1.2'deki "sınıra dayanma" bunun sonucu olabilir).
- [ ] İş parçası için pim ölçüsü M (iç/dış dişli, tek/çift diş) ve toleranstan kesme hedefi ekle.
- [ ] 170,04 / 158,51 farkı: notların kaynağı (ölçüm mü, program çıktısı mı) netleşince tekrar karşılaştır.
- [ ] αg0 ve yan boşluk açısı: çakı programının "Gelişmiş geometri" değerleriyle karşılaştır (programda ζ0 = 3°, uygulamanın formülü 0°52' veriyor; tanımlar farklı olabilir).
- [ ] Bileme ömrü: "Aşınma" sekmesindeki değerlerle karşılaştır.

Doğru görünenler: involüt fonksiyonu ve tersi, standart çiftte aw ve αw, df2 kesilen = 2·aw + da0, Δb = Δda0 / (2·tan αk), bilemeyle x0'ın azalması.

## 2. Özellikler

- [ ] Adım adım kesme (zarf) simülasyonu: artılık, oyuntu ve sığ dip doğrudan görünsün.
- [ ] Helis iç dişli desteği (β).
- [ ] İngilizce dil seçeneği (Almanca önceliksiz).
- [ ] QR kodla iş paylaşımı.
- [ ] Logolu PDF imalat kartı.

## 3. Arayüz ve cihazlar

- [x] v7.0 Apple HIG yeniden tasarım (büyük başlık, gruplu listeler).
- [x] v7.1 Tek ekran simülasyon, tam ekran, Yeni / Bilenmiş / İkisi renkleri.
- [x] v7.2 Yüzen cam sekme çubuğu.
- [x] v7.3 Hata taraması düzeltmeleri.
- [x] v7.4 Telefon yatay / iPad / bilgisayar yerleşimi; fare tekerleği ve klavye kısayolları.
- [x] v7.5 Kesme verisi sekmesi: malzeme (37 çelik/döküm, paslanmaz dahil), çakı çeliği ve kaplama, bağlama rijitliği ile kesme hızı, çift strok sayısı, dönme ilerleme, radyal dalma ve süre önerisi. Değerler reçeteyle kaydedilir, imalat kartına eklenir.
- [x] v7.6 Kesme verisi Liebherr föyleriyle yeniden kalibre edildi: 3 paso (DSF + 2 RwR), n = 1000·vc/(π·H), hızlandırılmış geri dönüş seçeneği, MLC kaplama.
- [x] v7.7 Azdırma kesme verisi programı Kesme verisi sekmesine eklendi (Vargel | Azdırma); tamamen çevrimdışı (Google Fonts kaldırıldı), GearShaper önbelleği artık azdırma önbelleğini silmiyor.
- [ ] Gerçek iPhone'da doğrulanacaklar: iki parmakla yakınlaştırma, cam bulanıklığı, uzun basma engeli, yatay mod.

## 4. Bilinen sınırlamalar

- Kesme verisi (v7.6) Liebherr "Time Study Gear Shaping" föyleriyle kalibre edildi (LSE1200 ×3, LS500E ×1): strok sayısı n = 1000·vc/(π·H), 1. paso DSF dönme ilerleme π·m/8, radyal 0,004→0,002 / 0,010 / 0,008 mm/ÇS, finiş 0,5 + 0,3 mm. Strok sayıları ve hızlar 4 föyde birebir, süreler ±%5.
- Açık: 3 föyde malzeme yazmıyor → ASP30+TiN için 20 m/dk'nın Rm≈1000'e ait olduğu varsayıldı. Malzemesi bilinen föylerle (özellikle sementasyon ve paslanmaz) doğrulanmalı. ASP52+MLC katsayısı tek föye dayanıyor.

- Veriler yalnızca cihazda tutuluyor. Telefon değişirse Kart > Yedekleme ile aktarılmalı.
- iOS durum çubuğu ayarı, uygulama ana ekrana ilk eklendiğinde okunuyor.

## v7.8 — Vargel talaş kalınlığı
- 2B alın kesiti kesme simülasyonu (yeni çakı, düz dişli): her paso için en büyük talaş kalınlığı (kesici kenardan önceki yüzeye en kısa uzaklık).
- "Hedef talaş" alanı: 1. paso dönme ilerlemesi hedefe göre çözülür; finiş pasoları yalnız hedefi aşarsa düşürülür.
- Föy değerleriyle (m6 dış, ASP30) model: DSF ≈0,45 / 2. paso ≈0,32 / 3. paso ≈0,19 mm. İç dişlide talaşlar belirgin incedir.
- Açık: helis dişli (normal kesit), çakı aşınmış çapı, atölyede ölçülmüş talaşla doğrulama.

## v7.9 — DSF tur başına dalma
- Tablo: "Dalma / iş turu" (DSF: en kalın ilk-tur katmanı x* = I·N/(1+(I−F)·N/T) ve paso sonu F·N).
- Talaş kalınlığı DSF'de iki noktada: ilk tur katmanı ve paso sonu. Hedef girilirse dönme ilerleme paso sonuna, başlangıç dalması ilk tur katmanına göre çözülür.
- Her paso kendi eksen mesafesinde simüle ediliyor (önceden hepsi son eksen mesafesindeydi).
- Not: tur başına dalma talaşın kalınlığı değil, kesme derinliğidir; kalınlık esas olarak dönme ilerlemeye bağlı, dalma büyüdükçe azalan oranda artar (m6 dış: 0,25 mm/tur → 0,25; 1 → 0,55; 2 → 0,79 mm).

## v8.0 — Liebherr kuralı ve föy düzeni
- 4 föyün hepsi iç dişli (diş sayısı eksi). Gerçek çakılarla model: DSF ilk tur 0,38–0,47 / son 0,23–0,26; 2. paso 0,13–0,15; 3. paso 0,07–0,10 mm (C föyü MLC: 0,24 / 0,18 / 0,13 / 0,10).
- Kural: DSF 8 DH/diş (πm/8); finiş dönme ilerlemesi talaş 0,14 / 0,085 mm olacak şekilde çözülür (föylere göre ±%15). DSF dalma: normal 0,004→0,002, sert/yüksek hız (MLC, AlCrN Pro) 0,001 sabit.
- Sonuç "Time Study Gear Shaping" föy düzeninde; föy A girdisiyle süre 53,71 dk (föy 53,32).
- Açık: dış dişli için föy yok (aynı talaş hedefi uygulanıyor); 720° dönme açısı (föy C 3. paso) modellenmedi.

## v8.1 — Programlar ayrıldı
- Azdırma (azdirma/) GearShaper içinden kaldırıldı; iki ayrı PWA. Kök sw.js azdirma/ isteklerine karışmaz, azdırma kendi önbelleğini kullanır (azdirma-v4).

## v8.2 — Kaba hız 20 m/dk sınırı
- Rm eğrisi yalnız düşürür (Rm < 1000 için hız artmaz). "Kaba hız sınırı" alanı varsayılan 20 m/dk, finiş sınırı × finiş katsayısı (25).

## v8.3 — Hız sınırı tüm pasolar
- Atölye: 20 m/dk üstünde yüzey ısınması / yanık talaş. Sınır tüm pasolara uygulanır (20/20/20); elle girilen hız sınırı aşarsa uyarı.

## v8.4 — Kaba / finiş hız sınırları ayrı
- Kaba 20 m/dk (yanık talaş), finiş föylerdeki gibi ×1,25 → 25 m/dk (ayrı alan). Finiş talaşı ince → ısı yükü (h·v) kabadan düşük.
- Strok fazlası >15 mm ise uyarı (föy B: 298,62 mm strok, F 63 → n 21,3; muhtemelen föy hatası).

## v8.5 — Paso ayarları (sürgüler)
- Her paso: talaş hedefi, kesme hızı, dönme ilerleme, radyal dalma sürgüleri (aralıklar GSCUT.range). Talaş hedefi ↔ dönme ilerleme birbirini dışlar; ↺ öneriye döner. Tek hedef (hT) paso başına h1/h2/h3 oldu.

## v8.6 — Takımlar formu tasarımdan dolar
- Takımlar sekmesi açılınca "Atölye çakısı ekle" formunun boş alanları Tasarımdaki çakıyla (z0, x0, da0, αk, H, dB) dolar; "Tasarımdan al" hepsinin üzerine yazar; aynı çakı listede varsa not.

## v8.7 — Hedef kök farkı 0
- Çözücü ha0* ızgarası yerine her da0 için ha0*'ı (0,6–1,8) yeni çakıda rootD = 0 olacak şekilde ikiye bölmeyle çözer. Bilendikçe kök derinleşir (+0,4–0,9 mm örneklerde); sınır eşik rootHi (·m).

## v8.9 — Talaş hedefi üst sınır
- Hedef artık kesin üst sınır (≤ hedef, ≥ %92), ince örneklemeyle doğrulama. DSF'de seçenek: talaş + tur başına dalma ≤ hedef (varsayılan; F = hT·s/(π·d2) sabit) ya da yalnız talaş. Finiş pasolarında derinlik > hedef ise uyarı.

## v9.0 — Talaş sıkışma katsayısı
- λ (varsayılan 1,5; atölye ölçümü dış m5 z46 1. kesim: ölçülen 0,40 / model 0,26). Ölçülecek talaş ≈ λ × kesilen talaş gösterilir. Hedef talaş "ölçülen" (varsayılan, ÷λ) veya "kesilen" olarak girilebilir.

## v9.1 — Klavyeyle giriş, föy oranlı hızlar
- Paso ayarlarında her değer klavyeyle girilir (talaş hedefi yalnız klavye; diğerleri klavye + sürgü). Finiş hızı = kaba × föy oranı (MLC 1,5, diğer 1,25); finiş sınırı boşsa kaba sınır × oran.

## v9.2 — Çökme düzeltmesi
- Bazı çakı diş sayılarında (ör. z0 ≤ 30, geçersiz tasarım) talaş simülasyonu önceki yüzeyi bulamıyor, tek hesap 8–38 sn sürüyordu; iPhone sayfayı öldürüyordu ve kayıtlı z0 yüzünden her açılışta yeniden çöküyordu. Artık ışın taraması 0,3·m (1,5–9 mm) ile sınırlı, yüzey bulunamazsa talaş "—" (hesaplanamadı), her simülasyon en çok 1,5 sn sürer.
