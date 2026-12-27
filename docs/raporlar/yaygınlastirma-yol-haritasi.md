# Menü Etiket: İşe Alım ve Yaygınlaştırma Yol Haritası (Karar Belgesi)

Tarih: 27.12.2026 · Hazırlayan: Ofis yöneticisi · Durum: Taslak, CEO kararı bekleniyor · Bu belge için kod yazılmadı.

> **Etiketlerin anlamı:** [Tahmin] ofisin varsayımı demek. [Doğrulanamadı] ise bilginin resmi metinden teyit edilemediği anlamına geliyor; bu bilgiler ticari blog ve haber özetlerinden alındı. Resmi Gazete ve Tarım ve Orman Bakanlığı siteleri bu ortamdan açılamadı. Fiyatların tamamı senaryodur.

## 0. Yönetici özeti

1. **Önce bir düzeltme: v0 aslında yayında değil.** Repo kamuya açık, ama GitHub Pages hiç açılmamış (`has_pages: false`) ve calojemax.github.io/menu-etiket adresi 404 dönüyor (27.12.2026 kontrolü). Pilot başlamadan önce Pages'in açılması için CEO kararı gerekiyor (Karar 0).
2. **Pazar kalabalık.** "Yönetmeliğe uygun QR menü" satan çok sayıda yerli firma var: POS yazılımları (SambaPOS, Robotpos) ve QR menü servisleri (MONU, GetQR, NICEMENU, QRbox, Garsonsuz, Menulook vb.). Fiyatlar 0 ile yaklaşık 2.500 TL/ay arasında. Biz de "bir QR menü daha" olarak çıkarsak kazanamayız.
3. **Önerdiğim konumlama:** *Tariften doğru beyan.* Ürün, tarif ve gramajdan içerik listesini, alerjenleri ve 2027'de kaloriyi otomatik çıkarıyor; menüyü haftalık döngüyle yönetiyor. Buna "menünüzü biz girelim" kurulum hizmeti eklenir. Birincil hedef menüsü her gün değişen **kurumsal yemekhaneler, catering firmaları ve bağımsız lokantalar**; QR menü firmaları bu segmenti iyi karşılamıyor [Tahmin].
4. **Satış kanalı:** asıl kaldıraç gıda mühendisleri ve danışmanlar. İşletmeler mevzuat konusunda zaten onlara soruyor; bizim için onlar hem satış kanalı hem doğruluk güvencesi [Tahmin].
5. **2A kararıyla çelişki:** pilot cihazda saklama ve dosya yedeğiyle yürür. Ama ücretli satış; çoklu şube, kalıcı QR, fatura ve destek gerektirir. Bunlar da sunucu ve hesap demek. Bu konu Faz 2'den önce CEO kararına bağlanmalı.
6. **Kapasite:** haftada yaklaşık 12 saatle pilot yapılabilir. Bölgesel aşama için en az yarı zamanlı bir saha ve kurulum elemanı gerekiyor (işe alım kararı).

## (a) Hedef müşteri segmentleri

| Segment | İhtiyaç | Karar verici | Satın alma süreci | Ödeme isteği [Tahmin] | Bizim için önceliği |
|---|---|---|---|---|---|
| **Kurumsal yemekhane ve catering** (fabrika, ofis, şantiye yemeği) | Her gün değişen 4–6 çeşit, yüzlerce porsiyon. Haftalık menü panosu. İşveren ve iş güvenliği denetimi. | Catering firmasında işletme veya kalite müdürü ve gıda mühendisi; müşteri tarafında idari işler. | 2–6 hafta. Teklif gerekir, bazen müşteri firmanın onayı da. | Orta–yüksek. Mutfak başına aylık ödeme makul. | **1 (birincil).** Ürünümüz tam bu iş akışı için yapıldı. |
| **Bağımsız lokanta, ev yemekleri, esnaf lokantası** | Değişen tabildot, basit A4 pano, düşük fiyat. | İşletme sahibi. | Aynı gün ile 2 hafta. Yüz yüze ikna ve güven gerekir. | Düşük–orta. Fiyata çok duyarlı. | **2.** Hacim burada; kurulum hizmetiyle satılır. |
| **Bağımsız kafe ve restoran** (sabit menü) | Sabit menü, QR menü, görsellik. Çoğunda zaten bir QR menü var. | İşletme sahibi veya ortaklar. | Kısa. | Düşük. Mevcut QR menüsüne "alerjen ve içerik" eklentisi ister. | **3.** QR menü firmalarıyla rekabet sert. Entegrasyonla girilir (d). |
| **Zincirler** (ulusal ya da aynı ilde 3+ şube) | Merkezi reçete, şubelere dağıtım, POS ve ERP entegrasyonu. | Genel merkezde satın alma, kalite ve BT. | 3–9 ay. Güvenlik ve sözleşme süreci var. | Yüksek ama kurumsal gereksinimleri var. | **4 (2027 sonu).** Son tarihleri daha erken ve büyük ölçüde geçmiş [Doğrulanamadı]. Muhtemelen bir çözüm seçmişler. |
| **Okul, hastane ve kamu mutfakları** | Diyet ve alerjen hassasiyeti yüksek, çocuk ve hasta güvenliği. | Müdürlük, diyetisyen, ihale komisyonu. Çoğu zaman catering ihalesiyle. | Kamu alım mevzuatı nedeniyle 3–12 ay. | Düşük, bütçeye bağlı. | **5.** Doğrudan değil, catering firması üzerinden dolaylı girilir. |

## (b) Mevzuatın yarattığı fırsat ve aciliyet

Bu bölüm 27.12.2026'da Resmi Gazete metniyle kısmen doğrulandı. Ayrıntılar `docs/mevzuat.md` dosyasında.

| Konu | Bilgi | Durum |
|---|---|---|
| Kapsam | Yönetmelik toplu tüketim yerlerini de kapsıyor (RG 26.01.2017, Madde 2/3). | ✓ Doğrulandı |
| Menüde zorunlu bilgiler (yönetmelik) | Ad, 14 alerjen, alkol ve domuz bilgisi; menü, tahta ya da broşürle sunulur (Madde 15/5). | ✓ Doğrulandı |
| Kılavuz bağlayıcı | İşletmeler Bakanlık kılavuzlarına uymak zorunda; 2024 değişikliğine uyum için son tarih 31.12.2026 (RG 06.04.2024, 32512). | ✓ Doğrulandı |
| Domuz ifadesi | "Domuzdan elde edilen … içerir" (2024 değişikliği, Ek-2 satır 7.1). | ✓ Doğrulandı. v0'daki ifade düzeltilmeli. |
| İçerik ve kalori takvimi | Zincirler 01.07.2026; diğerleri içerik 31.12.2026, enerji 31.12.2027. **Yönetmelik metninde yok**, büyük olasılıkla kılavuzda. | [Doğrulanamadı] Kılavuz okunamadı. |
| QR ve "karekod uyarısı" | Dijital ekran ve QR'ın kabul edildiği söyleniyor. | [Doğrulanamadı] Kılavuz okunamadı. |
| Denetim ve ceza | Yaptırım 5996 sayılı Kanuna göre uygulanır (Madde 51). Bloglardaki "%1 ciro" ve "ürün başına yaklaşık 3.973 TL" tutarları doğrulanamadı. | Dayanak ✓, tutarlar [Doğrulanamadı]. **Satışta ceza tutarı kullanılmamalı.** |

**Fırsat ve aciliyet [Tahmin]:**
- 1 Ocak 2027'den itibaren denetimlerde içerik beyanı aranacak. Ocak ve Şubat 2027'de "geç kalanlar" dalgası bekleniyor.
- 31.12.2027 kalori son tarihi, ikinci ve daha büyük dalgayı getirecek. Kaloriyi tariften elle hesaplamak işletmeler için zor; asıl katma değerimiz burada.
- **Satış dili korkuya dayanmamalı.** "Cezadan korunun" yerine "beyanınız tarifinizle tutarlı olsun, denetimde gösterin" denmeli. Hem doğru hem de hukuken daha güvenli.

**Yapılacak iş:** K1 kartının kalan kısmı Bakanlık kılavuzunun okunması. tarimorman.gov.tr bu ortamdan bağlantıyı reddediyor.

## (c) Ürün paketleme ve fiyat modeli (TL, KDV hariç, hepsi [Tahmin])

Karşılaştırma noktaları (satıcı sitelerinden):
- MONU: 0 / 249 / 699 / 1.299 / 2.499 TL/ay
- GetQR: 0 / 690 / 1.490 / 2.490 TL/ay
- NICEMENU: 299 / 799 TL/ay (alerjen ve kalorinin yapay zekâyla çıkarıldığı iddiasıyla)
- QRbox: 480 TL/ay veya 4.200 TL/yıl
- Uğurlu Menü: 4.000 ile 8.000 TL/yıl
- Internetdedektifi: tek seferlik 3.000 TL

| Paket | İçerik | Senaryo A (düşük) | Senaryo B (önerilen) | Senaryo C (yüksek) |
|---|---|---|---|---|
| **Ücretsiz** | 1 işletme, 15 tarif, A4 pano, QR. Cihazda saklama. | 0 | 0 | 0 |
| **Lokanta** (işletme başına) | Sınırsız tarif, haftalık menü, dosya yedeği, e-posta desteği. | 199/ay | 349/ay | 549/ay |
| **Yemekhane / Catering** (mutfak = şube başına) | Lokanta paketine ek olarak çoklu kullanıcı, beyan geçmişi (denetim için), 2027'de kalori. | 690/ay | 990/ay | 1.490/ay |
| **Zincir** | Merkezi reçete, şube dağıtımı, entegrasyon. | Teklifle | Teklifle | Teklifle |
| **Kurulum hizmeti** (menüyü biz gireriz, en fazla 40 tarif) | Tarif kartlarının toplanması, girişi, tedarikçi etiketi listesi, ilk pano. | 1.500 | 2.500 | 4.000 |
| **Baskı / QR stand paketi** | 5 masa standı ve 1 A3 pano çerçevesi. | Maliyet + %30 | Maliyet + %40 | Maliyet + %50 |
| **Yıllık ödeme** | 2 ay ücretsiz. | | | |

- **Ücretsiz deneme:** 30 gün, Yemekhane paketinin tüm özellikleriyle. Pilot işletmelerine 2027 sonuna kadar ücretsiz kullanım verilir; karşılığında referans ve geri bildirim istenir.
- **Gelir örneği [Tahmin], Senaryo B:** 40 ücretli işletme (25 lokanta, 15 mutfak) aylık 25 × 349 + 15 × 990 ≈ 23.700 TL tekrarlayan gelir eder. Buna 40 × 2.500 = 100.000 TL tek seferlik kurulum geliri eklenir.
- **Baskı paketi:** stok tutmamak için tedarikçiye yönlendirme ve komisyon modeli önerilir. Ödeme ve tedarik işi CEO kararına bağlıdır.

## (d) Satış ve dağıtım kanalları

| Kanal | Nasıl çalışır | Maliyet | Beklenen etki [Tahmin] | Öncelik |
|---|---|---|---|---|
| **Gıda mühendisleri ve danışmanlar** | Danışmana ücretsiz "uzman hesabı" verilir; danışman müşterilerini ekler. İlk yıl %20 gelir payı veya kurulum hizmetini danışmanın yapması. | Düşük | Yüksek. Hem güven hem doğruluk sağlar. | **1** |
| **Catering tedarikçileri ve gıda toptancıları** | Tedarikçi, ürünlerinin alerjen ve içerik verisini veritabanımıza verir; karşılığında müşterilerine bizi önerir. "Tedarikçi etiketini kontrol et" sorununu da çözer. | Düşük | Orta–yüksek | **2** |
| **Doğrudan saha satışı** | Pilot ilde lokantalara kapı kapı ziyaret, A4 pano örneğiyle. | Zaman yoğun | Pilot için şart, ölçeklenmez. | **3** (Faz 1–2) |
| **Esnaf odaları ve dernekler** (lokantacılar odası, TÜRES, TESK bağlıları vb.) | Bilgilendirme semineri, üyelere indirim. | Düşük | Orta, yavaş. Güven sağlar. | 4 |
| **POS ve adisyon yazılımı ortaklıkları** | İçerik ve alerjen motorumuzun API veya eklenti olarak sunulması. | Yüksek (sunucu ve API gerekir) | Yüksek ama Faz 3'te. Rakiplerin bir kısmı zaten POS firması. | 5 (Faz 3) |
| **Muhasebeciler** | Küçük işletmeye "mevzuat hatırlatması" ile tavsiye. | Düşük | Düşük–orta | 6 |
| **Dijital pazarlama** | "Menüde içerik ve kalori zorunluluğu" aramaları için ücretsiz rehber sayfa ve ücretsiz paket. | Düşük (içerik) | Orta, rekabetçi anahtar kelimeler. | Faz 2 |

Dışarıyla her iletişim (danışman, oda, tedarikçi) CEO onayından sonra başlar. Bu belge kimseyle iletişim kurmaz.

## (e) Devreye alma süreci: ilk görüşmeden canlı menüye

| Adım | Ne yapılır | Biz | İşletme | Süre [Tahmin] |
|---|---|---|---|---|
| 1. İlk görüşme | İhtiyaç, menü tipi, şube sayısı; örnek A4 pano gösterilir. | ✓ | ✓ | 30 dk |
| 2. Teklif ve sözleşme | Paket, kurulum ve sorumluluk maddesi (h). | ✓ | Onay | 1–3 gün |
| 3. Veri toplama | Tarif kartları veya fotoğrafları, porsiyon gramajları, kullanılan paketli ürünlerin marka ve etiket fotoğrafları. | Şablon gönderilir | Toplar | 1–5 gün |
| 4. Giriş | Tarifler girilir, eşleşmeyen malzemeler ve tedarikçi etiketleri işlenir. | ✓ (kurulum hizmetinde) | ✓ (kendi yaparsa) | 20 tarif: 3–5 saat |
| 5. Kontrol | Her tarifin içerik ve alerjen çıktısı işletmeye gönderilir. İşletme ya da gıda mühendisi **yazılı olarak onaylar**. | Rapor | **Onay (zorunlu)** | 1–2 saat |
| 6. Yayın | QR adresi ayarlanır, A4 pano ve QR stand basılır, karekod uyarısı asılır. | ✓ | Asar | 1 saat |
| 7. Eğitim | Günlük menü seçimi, yeni tarif ekleme, yedek alma. | ✓ | ✓ | 30 dk |
| 8. Takip | 2. hafta kontrolü: eksik alerjen, QR okunuyor mu, kullanım. | ✓ | ✓ | 20 dk |

**İşletme başına toplam (kurulum hizmetiyle):**
- Bizim tarafımızda yaklaşık 6–8 saat, işletme tarafında yaklaşık 3–4 saat. Takvim olarak 1–2 hafta.
- Haftalık 12 saatlik kapasiteyle, ürün geliştirmeye ek olarak, en fazla **1 işletme/hafta** kurulabilir. Ölçek için kurulum elemanı şart.

## (f) Pilot planı (Ocak–Mart 2027)

- **Pilotun yapısı:**
  - **Sayı ve dağılım:** 3–5 işletme; 2 kurumsal yemekhane veya catering mutfağı, 2 bağımsız lokanta ve en fazla 1 kafe.
  - **Yer:** tek il, mümkünse CEO'nun erişebildiği bir il [CEO kararı].
  - **Güvence:** en az 1 gıda mühendisi danışman sürecin içinde olur ve çıktıları denetler.
- **Ön koşullar:** K1 mevzuat teyidi, K2 testler, K3 dosya yedeği ve K4 sorumluluk metni bitmiş olmalı; Pages açılmış olmalı (Karar 0). Pilot sözleşmesinin hukuki gözden geçirmesi de tamamlanmalı.
- **Başarı ölçütleri:**

| Ölçüt | Hedef |
|---|---|
| Alerjen doğruluğu: gıda mühendisi denetiminde hatalı veya eksik alerjen | **0** (sıfır tolerans) |
| İçerik listesi doğruluğu: düzeltme gereken tarif oranı | %10'dan az |
| Kurulum süresi: işletme başına, bizim tarafımızda | 8 saatten az |
| Haftalık aktif kullanım: menüyü kendisi güncelleyen işletme | 5 işletmeden en az 3'ü, 4 hafta üst üste |
| QR kullanımı | Müşteri QR'ı okuyabiliyor; büyük menüde sorun yok (E5) |
| Ödeme isteği: Senaryo B fiyatına "öderim" diyen | 5 işletmeden en az 2'si |
| Tavsiye: "bir meslektaşına önerir misin?" (0–10) | Ortalama 8 ve üzeri |

- **Geri bildirim:** 2. ve 6. haftada 20 dakikalık görüşme ve kısa bir form. Bulgular `docs/pilot/` altında anonim olarak tutulur; işletme adı ancak izin verilirse yazılır.
- **Çıkış kararı (Mart sonu):** devam, değiştir ya da durdur. Ödeme isteği ölçütü tutmazsa fiyat ve konumlama yeniden ele alınır.

## (g) Rakipler ve alternatifler

| Alternatif | Ne sunuyor | Zayıf yanı (bize göre) [Tahmin] |
|---|---|---|
| POS ve adisyon yazılımları (SambaPOS, Robotpos vb.) | Menüye alerjen ve kalori alanı, mevcut müşteri tabanı | Alanları işletme elle doldurur. Tariften hesaplama sınırlı veya yok [Doğrulanamadı]. |
| QR menü servisleri (MONU, GetQR, NICEMENU, QRbox, Garsonsuz, Menulook, Cherryo vb.) | Uygun fiyatlı QR menü, alerjen ve kalori alanları, bazılarında yapay zekâyla tahmin | Sabit menüye göre tasarlanmış. Yemekhanenin günlük ve haftalık döngüsü zayıf. Yapay zekâ tahmini tariften hesaplama değil, sorumluluk riski taşıyor. |
| Etiket ve kalori hesaplama programları (Dijital Porsiyon vb.) | Ambalajlı ürün etiketi, besin değeri | Menü ve QR akışı ikincil [Doğrulanamadı]. |
| Gıda mühendisi danışmanlığı ve laboratuvar | Kişiye özel hesap ve analiz | Pahalı ve yavaş; menü değiştikçe tekrar gerekiyor. |
| Excel ve el yazısı pano | Ücretsiz | Hata riski yüksek, kalori hesabı zor, kayıt tutulmuyor. |

**Farkımız (iddia edilecekler, hepsi teste bağlı):**
- İçerik ve alerjen beyanı tariften ve gramajdan, kural tabanlı ve açıklanabilir biçimde çıkar; tahmin kullanılmaz.
- Yemekhane iş akışı hazır: haftalık menü, günlük A4 pano ve QR.
- Kurulum hizmeti var ve gıda mühendisi onaylı süreçle yürür.
- 2027'de TÜRKOMP verileri ve Ek-10 katsayılarıyla kalori hesaplanır (K7 kararına bağlı).

**Not:** NICEMENU benzeri firmaların "yapay zekâyla alerjen" iddiası bizim için hem bir tehdit (fiyat) hem bir fırsat (güven). Satış dilinde bunun karşısına "açıklanabilir, onaylı beyan" konulmalı.

## (h) Hukuki çerçeve (⚖ = hukuk görüşü gerekli)

- **Sorumluluk:**
  - [Tahmin] Gıda mevzuatında beyanın doğruluğundan gıda işletmecisi sorumlu. Biz bir hesaplama aracı sunuyoruz. ⚖ Bu ayrımın sözleşmede ve uygulamada nasıl kurulacağına hukukçu karar vermeli.
  - **Kurulum hizmetinde risk büyüyor**, çünkü veriyi biz giriyoruz. Önlem olarak (e) tablosundaki 5. adım, yani işletmenin yazılı onayı, zorunlu olmalı. Sözleşmeye "işletmenin verdiği tarif ve tedarikçi bilgisine dayanır" maddesi konmalı. ⚖ Mesleki sorumluluk sigortası gerekip gerekmediği de sorulmalı.
  - Ürün içinde sorumluluk ve uyarı metni bulunmalı; bu, K4 kartının işi.
  - ⚖ Gıda mühendisi ortaklarıyla yapılacak sözleşmede sorumluluk paylaşımı ve gelir payı belirlenmeli.
- **Sözleşme:** abonelik ve hizmet sözleşmesi, mesafeli sözleşme kuralları (işletmeler tacir olduğu için B2B), iptal ve iade koşulları, kullanım koşulları, fikri mülkiyet (tarifler işletmenindir). ⚖
- **KVKK:**
  - Bugün sunucuda kişisel veri tutulmuyor; veriler cihazda duruyor.
  - Hesap ve sunucu kurulursa (Faz 2) kullanıcı adı, e-posta ve fatura bilgisi tutulacak. Bu durumda aydınlatma metni, gizlilik politikası, VERBİS yükümlülüğü ve yurt dışına veri aktarımı (sunucu yeri) konuları ortaya çıkar. ⚖
  - Müşterinin QR menüyü açarken kişisel verisi toplanmamalı. Analitik eklenecekse çerez ve aydınlatma metni gerekir. ⚖
- **Ticari:** fatura ve e-fatura yükümlülüğü, şirketin bu hizmeti hangi tüzel kişilikle satacağı. ⚖ ve CEO kararı.
- **Pazarlama dili:** "uyumlu", "cezadan korur" gibi kesin iddialar kullanılmamalı. ⚖

## (i) Ürün gereksinimleri ve 2A kararıyla çelişen noktalar

| Satış modelinin ihtiyacı | Neden | 2A (cihaz + dosya yedeği) ile uyumu |
|---|---|---|
| Kalıcı ve kısa QR adresi (menü değişince QR aynı kalır) | Basılı QR stand her gün değiştirilemez. Bugünkü QR menünün tamamını adreste taşıyor (E5). | **Çelişir.** Sunucu veya en azından statik yayın gerekir. |
| Çoklu kullanıcı ve çoklu cihaz (aşçı, müdür, gıda mühendisi) | Yemekhanede birden fazla kişi çalışıyor. | **Çelişir.** Hesap ve senkron gerekir. |
| Çoklu şube ve merkezi reçete | Catering ve zincir müşterileri. | **Çelişir.** |
| Danışman paneli (bir uzmanın birden çok işletmesi) | Birinci satış kanalı. | Kısmen. Dosya yedeğiyle işletme değiştirerek idare edilebilir, ama ölçeklenmez. |
| Beyan geçmişi ("o gün hangi etiket vardı?") | Denetim, Yemekhane paketinin değeri. | Kısmen. Cihazda tutulabilir, yedekle taşınır. |
| Abonelik, ödeme ve fatura | Gelir. | **Çelişir.** Ödeme altyapısı ve hesap gerekir; ofis kuralı 2 nedeniyle CEO kararı şart. |
| Tedarikçi ürün veritabanı (marka bazlı alerjen) | Kanal 2 ve doğruluk. | Uyumlu. Uygulamaya gömülü veri olarak dağıtılabilir. |
| Kalori modülü (TÜRKOMP ve Ek-10) | 31.12.2027. | Uyumlu, veri lisansına bağlı (K7). |
| Pilot için: dosya yedeği, sorumluluk metni, testler, çevrimdışı kullanım | Pilot güvenliği. | Uyumlu (K2–K6). |

**Öneri:** 2A, pilot (Faz 1) için yeterli. Faz 2 başlamadan, yani en geç Mart 2027 sonunda, "sunucu ve hesap" kararı verilmeli. Önceden bir mimari notu hazırlanmalı; maliyet, KVKK ve servis seçeneklerini içermeli. Hesap açılmaz, ödeme yapılmaz.

## (j) 2027 için 3 aşamalı yol haritası

| | **Faz 1: Pilot** (Ocak–Mart) | **Faz 2: Bölgesel** (Nisan–Eylül) | **Faz 3: Ölçek** (Ekim–Aralık, kalori dalgası) |
|---|---|---|---|
| Hedef işletme | 3–5 (ücretsiz) | 40–60 aktif, 20–30 ücretli | 150–250 aktif, 80–120 ücretli |
| Hedef aylık tekrarlayan gelir [Tahmin, Senaryo B] | 0 | 10.000–15.000 TL | 40.000–60.000 TL |
| Kanal | Doğrudan + 1 gıda mühendisi | 3–5 danışman, 1 tedarikçi, 1 oda veya dernek, rehber sayfa | Danışman ağı (15+), 1 POS veya QR menü ortaklığı, 2–3 il |
| Ürün | K1–K8, Pages yayını, pilot geri bildirimleri | Sunucu ve hesap (karar verilirse), kalıcı QR, danışman paneli, beyan geçmişi, fatura | Kalori modülü, çoklu şube, entegrasyon API'si |
| Ekip | Ofis + alt ajanlar (12 sa/hafta) | Yarı zamanlı saha ve kurulum elemanı (işe alım), danışmanlar gelir paylı | Tam zamanlı kurulum ve destek, 1 satış ve kanal sorumlusu |
| Çıkış ölçütü | (f) tablosundaki ölçütler | Ücretli dönüşüm %40 ve üzeri; aylık kayıp %5'in altında | 31.12.2027'ye kadar müşterilerin %90'ında kalori beyanı yayında |
| **CEO'dan istenen kararlar** | İl seçimi, pilot sözleşme metni (hukuk), Pages yayını | Sunucu ve hesap, ödeme altyapısı, fatura kesecek tüzel kişilik, işe alım ve bütçe, fiyat senaryosu | Ortaklık anlaşmaları, ek il, ek işe alım, zaman payının artırılması |

## CEO'dan istenen kararlar (bu belge için)

**Karar 0: GitHub Pages yayını.** Repo ayarlarından Pages'in `main` dalının kök klasörüyle açılması. Bu işlem, şu anki v0'ı herkese açık hale getirir.
- A) **(Önerim)** Pages, K1 ve K4 kartları main'e birleştirildikten sonra açılsın. Böylece sorumluluk metni olmadan yayına çıkılmaz.
- B) Pages hemen açılsın.
- C) Pilot sonrasına kadar kapalı kalsın; pilot işletmelere özel bağlantı verilsin.

Not: Pages'i açacak API bu ortamdan kapalı. CEO'nun bunu repo ayarlarından kendisinin yapması gerekiyor.

**Karar 1: Birincil segment**
- A) **(Önerim)** Kurumsal yemekhane ve catering ile bağımsız lokantalar.
- B) Kafe ve restoranlar (QR menü pazarı).
- C) Zincirler.

**Karar 2: Birincil satış kanalı**
- A) **(Önerim)** Gıda mühendisleri ve danışmanlar, gelir paylı.
- B) Doğrudan saha satışı.
- C) POS ortaklığı (sunucu gerektirir).

**Karar 3: Fiyat senaryosu (Faz 2 için, pilotta ölçülecek)**
- A) Senaryo A (düşük).
- B) **(Önerim)** Senaryo B.
- C) Senaryo C (yüksek).

**Karar 4: Kurulum hizmeti verilsin mi?**
- A) **(Önerim)** Evet, ücretli ve işletmenin yazılı onayı zorunlu olarak; önce hukuk görüşü alınarak.
- B) Hayır, işletmeler menüyü kendileri girsin.

**Karar 5: Pilot ili ve takvimi**
- CEO pilot ilini seçsin. Önerim: Ocak 2027'nin ikinci yarısında başlayan 10 haftalık bir pilot.

**Karar 6: Hukuk görüşü**
- ⚖ işaretli maddeler için Faz 1 içinde dışarıdan avukat görüşü alınsın mı?
- **Önerim: evet**, pilot sözleşmesinden önce. Bütçe ve kişi seçimi CEO'da.

**Karar 7: Sunucu ve hesap (2A'nın gözden geçirilmesi)**
- Bugün karar gerekmiyor. Mart 2027 sonunda mimari notu ile birlikte karara sunulacak.

## Kaynaklar (doğrulanmamış; ticari ve haber sayfaları, 27.12.2026'da erişildi)

- Mevzuat özetleri:
  - [Kırıkkale TSO mevzuat notu (PDF)](https://www.kirikkaletso.org.tr/ktso/dosyalar/g%C4%B1da%20etiketi%20mevzuat%C4%B1.pdf)
  - [Robotpos rehberi](https://www.robotpos.com/blog_new/menude-kalori-ve-alerjen-bilgisi-zorunlulugu-2026)
  - [SambaPOS](https://sambapos.com/tr/restoranlarda-alerjen-icindekiler-ve-kalori-bilgisi-zorunlulugu-2026-menunuz-hazir-mi/)
  - [Menulook](https://menulook.io/tr/rehberler/menude-kalori-ve-alerjen-zorunlulugu)
  - [QR Menü Yönet](https://www.qrmenuyonet.com/yasal-bilgilendirme)
  - [Alesta](https://alestaweb.com/haber/menude-icindekiler-ve-kalori-zorunlulugu-2026-qr-menu)
  - [Cumhuriyet](https://www.cumhuriyet.com.tr/turkiye/gida-etiketlerinde-kurallar-degisiyor-1-ocak-tan-itibaren-bu-urunler-raflarda-bulunamayacak-2564563)
  - [Karar](https://www.karar.com/guncel-haberler/restoran-ve-kafelerin-menulerinde-yeni-donem-31-aralikta-kapsam-2086452)
- Ceza iddiaları:
  - [Garsonsuz: 5996 ve denetim](https://garsonsuz.com/blog/5996-sayili-kanun-kapsaminda-menu-denetimi-ve-ceza-riski)
  - [Garsonsuz: ceza tutarları](https://garsonsuz.com/blog/menude-kalori-yazmama-cezasi)
  - [vRest](https://vrest.com.tr/blog/menu-yonetmeligi-alerjen-kalori-zorunluluk-2026)
- Fiyatlar:
  - [MONU](https://www.monu.com.tr/fiyatlandirma)
  - [GetQR](https://getqr.tr/blog/qr-menu-fiyatlari-2026)
  - [QRbox](https://qrbox.menu/tr/qr-menu-fiyatlari)
  - [NICEMENU](https://nicemenu.com.tr/)
  - [Uğurlu Menü](https://www.ugurlumenu.com/)
  - [Internetdedektifi](https://www.internetdedektifi.com/qr-menu)
  - [Dijital Porsiyon](https://dijitalporsiyon.com/)
- Resmi metinler:
  - [RG 26.01.2017, 29960 mük.](https://www.resmigazete.gov.tr/eskiler/2017/01/20170126M1-6.htm)
  - [RG 06.04.2024, 32512](https://www.resmigazete.gov.tr/eskiler/2024/04/20240406-17.htm)
  - Bakanlık kılavuzu okunamadı.
