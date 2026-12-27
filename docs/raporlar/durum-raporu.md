# Menü Etiket: Durum Raporu

Tarih: 27.12.2026 · Hazırlayan: Ofis yöneticisi · Kapsam: README, index.html, vendor/, git geçmişi

> **Önce bunu okuyun:** İçerik beyanı için son tarih olan 31.12.2026'ya **4 gün** kaldı. Bu süre, müşteri kazanıp onları uyumlu hale getirmeye yetmez. Gerçekçi hedef şu: 2026 sonuna yetişmeye çalışan işletmelere hemen kullanılabilen, güvenilir bir araç sunmak; asıl ürünü de 2027 ve kalori son tarihi olan 31.12.2027 için kurmak.

## 1. Ürün şu an ne yapıyor?

Tek bir `index.html` dosyası (yaklaşık 430 satır, vanilla JS). Sunucu yok; veriler tarayıcının localStorage'ında duruyor.

**Çalışan özellikler**
- **Tarifler:** yemek adı, kategori, pişmiş porsiyon gramı ve porsiyon başına çiğ malzeme gramı girilir.
- **İçerik listesi:** aynı malzemeler toplanır ve azalan gramaja göre sıralanır. Alerjen içeren bileşen kalın yazılır. Bileşik malzemelerin alt bileşenleri parantez içinde gösterilir, örneğin "Galeta unu (buğday unu, maya, tuz)".
- **14 alerjen:** yaklaşık 150 malzemelik hazır veritabanı var. Kullanıcı yeni malzeme ekleyebilir ve her satırda alerjeni elle değiştirebilir. Veritabanında bulunmayan malzeme için uyarı çıkar. Paketli ürünler (margarin, bulyon, sucuk, jelatin vb.) için "tedarikçi etiketini kontrol et" notu gösterilir.
- **Ek bilgiler:** alkol ve domuz türevi notu, çapraz bulaşma için serbest not alanı.
- **Menü ve pano:** haftalık menü (hafta içi 5 gün) ile yazdırılabilir A4 günlük pano. Panoda 14 alerjenin açıklaması ve bir QR kod bulunur.
- **QR menü:** müşteri telefonda `#m=<lz>` adresini açar. Menünün tamamı adresin içine sıkıştırılmıştır, bu yüzden sunucu gerekmez.
- **Yedekleme:** veriler JSON olarak panoya kopyalanır ve oradan geri yüklenir. Ayrıca örnek verilere dönme seçeneği, açık/koyu tema ve mobil uyumlu arayüz var.

Yerel tarayıcıda yaptığım duman testinde sayfa hatasız açıldı; içerik listesi ve pano notu doğru çıktı.

**Eksikler ve riskler**
| # | Eksik | Etkisi |
|---|---|---|
| E1 | Veriler yalnızca tek tarayıcıda. Hesap ve senkron yok, yedek elle panoya kopyalanıyor. | Tarayıcı temizlenince bütün tarifler kaybolur. Birden çok cihaz veya şube kullanılamaz. |
| E2 | PWA değil: manifest ve service worker yok. Yazı tipi Google Fonts'tan geliyor. | Uygulama kurulamıyor ve çevrimdışı çalışmıyor. Brifte "PWA" yazıyor ama durum bu değil. |
| E3 | Hiç otomatik test ve CI yok. | Alerjen motorunda yapılacak bir hata fark edilmeden canlıya gidebilir. |
| E4 | Kalori modülü yok. README'de "TÜRKOMP veri izni bekleniyor" yazıyor. | Bu modül 2027 son tarihi için gerekiyor. |
| E5 | QR, menünün tamamını adresin içinde taşıyor. | Yemek sayısı artınca QR çok yoğunlaşıyor ve küçük baskıda okunamıyor. Uygulama zaten 2200 karakterde uyarı veriyor. Menü değişince eski QR'lar da güncellenmiyor. |
| E6 | Su ve buharlaşma kuralı yok; liste çiğ gram sırasıyla diziliyor. Örnekte mercimek çorbası "Su, Kırmızı mercimek…" diye başlıyor. | [Tahmin] TGK'da eklenen su ve uçucu bileşenler için özel bir sıralama kuralı var. Bu kuralın yemekhane menüsüne nasıl uygulanacağı mevzuat ekibince kontrol edilmeli. |
| E7 | Miktar beyanı (QUID, "%… içerir") ve katkı maddesi sınıf adları (E kodları) yok. | [Tahmin] Bunlar açık (ambalajsız) gıdada zorunlu olmayabilir. [Doğrulanamadı] |
| E8 | Pano ve QR görünümü kalın yazıyı "2 veya daha fazla büyük harf" kuralıyla buluyor. | Kısaltma içeren bir malzeme adı, alerjen olmadığı halde kalın görünebilir. Küçük ama düzeltilmesi gereken bir hata. |
| E9 | Kim, ne zaman, hangi tarifi değiştirdi: kayıt tutulmuyor. | Denetimde "o gün hangi etiket vardı?" sorusu cevaplanamıyor. |
| E10 | Hukuki uyarı ve sorumluluk metni yok. Mevzuat bilgisi arama özetlerine dayanıyor. | Yanlış bir alerjen beyanı sağlık ve hukuk riski doğurur. |

## 2. En son gelinen nokta

- Git geçmişinde yalnızca 2 commit var, ikisi de 21.12.2026 tarihli: `3cd5cf5 Initial commit` ve `f2f47a1 Menü Etiket v0: içerik ve alerjen etiketleme`. Sonrasında hiçbir çalışma yok.
- Uzak depoda tek dal var: `main`. GitHub Pages yayını bu dalın kök klasöründen yapılıyor ve `.nojekyll` dosyası mevcut.
- Canlı site: calojemax.github.io/menu-etiket. **[Doğrulanamadı]** Bu ortamın ağ kuralları github.io'ya izin vermiyor, Pages API'sine de erişilemiyor. Canlıdaki sürümün `main` ile aynı olduğu, yani v0 olduğu varsayılıyor. [Tahmin]
- Gerçek kullanıcı, müşteri ya da geri bildirim kaydı yok.

## 3. 31.12.2026 içerik beyanı son tarihine göre durum

**Kısa cevap:** Tek şubeli, menüsü az değişen ve tariflerini kendisi girmeye istekli küçük bir işletme bu araçla 4 günde temel bir içerik ve alerjen beyanı hazırlayıp panoya asabilir. Ancak araç "uyumlu" demek için henüz yeterli güvenceyi vermiyor. Yeni müşteri kazanıp onu yılsonuna kadar uyumlu hale getirmek ise gerçekçi değil.

**Kritik eksikler (önem sırasıyla)**
1. **Mevzuat teyidi yok.** Hangi işletmeler kapsamda, açık gıdada beyanın biçimi ne olmalı, menü veya panoda göstermek yeterli mi, su sıralaması nasıl olmalı: bunların hiçbiri resmi metinden doğrulanmadı. [Doğrulanamadı] Son tarihin uzatılmış ya da yürürlüğün kademelendirilmiş olma ihtimali de kontrol edilmeli. [Doğrulanamadı]
2. **Veri kaybı riski (E1).** Bir işletmenin bütün beyanları tek bir tarayıcıda duruyor.
3. **Test yok (E3).** Alerjen motorunda bir hata, doğrudan bir müşterinin sağlığını etkiler.
4. **Sorumluluk metni yok (E10).**
5. QR'ın büyük menülerde okunmaması (E5) ve su sıralaması (E6).

**Sonuç:** 2026 sonu bizim için satış son tarihi değil. Bunun yerine bir "güven ve doğruluk" kilometre taşı olarak ele alınmalı. Ürünün ticari penceresi 2027 boyunca açık kalıyor: geç kalan işletmeler, denetimler ve kalori beyanı.

## 4. Önümüzdeki 2 hafta (28.12.2026 – 10.01.2027) için öncelikli iş kartları

Haftalık pay yaklaşık 12 saat, yani 2 haftada toplam yaklaşık 24 saat. Kartlar bu süreye göre boyutlandırıldı. [Tahmin]

| Sıra | Kart | Sorumlu ekip | Süre [Tahmin] | Bittiğinde |
|---|---|---|---|---|
| K1 | **Mevzuat teyidi:** TGK Gıda Etiketleme'nin açık gıda ve toplu tüketim maddeleri, son tarihler ve sıralama kuralının resmi metinden okunması. Sonuç `docs/mevzuat.md` dosyasına, kaynaklarıyla birlikte yazılır. | Ürün/Mevzuat | 3 sa | Her madde "doğrulandı" ya da "[Doğrulanamadı]" olarak işaretlenmiş olur. |
| K2 | **Motor testleri:** `analyze()` fonksiyonu ayrı bir modüle taşınır, Node test paketi yazılır (toplama, sıralama, alerjen, elle müdahale, bileşik malzeme) ve GitHub Actions CI kurulur. | Test | 4 sa | CI yeşil olur; 14 alerjenin her biri için en az bir test bulunur. |
| K3 | **Veri güvenliği:** dosyaya yedek indirme (.json) ve dosyadan geri yükleme eklenir. Haftalık "yedek al" hatırlatması, ilk açılışta da "veriler yalnızca bu cihazda" uyarısı gösterilir. | Web | 3 sa | Yedek, tarayıcı temizlendikten sonra geri yüklenebilir; testi K2'de yazılır. |
| K4 | **Sorumluluk ve uyarı metni:** pano, QR görünümü ve uygulama içine eklenir. | Ürün/Mevzuat + Web | 1 sa | Metin üç yerde de görünür. |
| K5 | **Hata düzeltmeleri:** E8'deki kalın yazı hatası giderilir. Su sıralaması K1'in sonucuna göre düzeltilir. | Web + Test | 2 sa | Regresyon testleri yazılmış olur. |
| K6 | **Gerçek PWA:** manifest, service worker ve yerel yazı tipi eklenir; uygulama çevrimdışı çalışır. | Web | 3 sa | Uçak modunda açılır; Playwright testiyle doğrulanır. |
| K7 | **Kalori modülü hazırlığı:** TÜRKOMP veri lisansının ve Ek-10 katsayılarının araştırılması, veri modelinin taslağı. Kod yazılmaz. | Ürün/Mevzuat | 3 sa | CEO'ya karar notu sunulur. |
| K8 | **Pilot hazırlığı:** 1–2 işletmeyle kullanım için kısa bir "nasıl kullanılır" sayfası ve geri bildirim formu (yalnızca metin, hesap açılmaz). | Ürün | 2 sa | Sayfa ofis dalında hazır olur. |

Toplam yaklaşık 21 saat; yaklaşık 3 saat yedek pay kalıyor. K1–K4 ilk hafta yapılır, K5–K8 ikinci hafta.

**Önerilen ekip planı**
- **Ürün/Mevzuat mühendisi:** K1, K4 (metin), K7, K8. Gerektiğinde derin araştırma yapar. Doğrulanamayan her bilgiyi etiketler.
- **Web mühendisi:** K3, K5, K6. Her iş `ofis` dalından açılan bir özellik dalında yapılır.
- **Test mühendisi:** K2 önce gelir, çünkü diğer kartların "bitti" tanımı bu teste bağlı. K3, K5 ve K6'nın testlerini de yazar.
- **Ofis yöneticisi (ben):** sıralama, kod incelemesi ve haftalık raporlama. `main`'e birleştirme isteği yalnızca CEO onayıyla açılır.

## 5. CEO'dan istenen kararlar

**Karar 1: 31.12.2026 hedefi**
- A) **(Önerim)** Yılsonuna kadar yalnızca K1 ve K4 kartlarını yapıp canlıya alalım: mevzuat teyidi ve sorumluluk metni. Satış hedefi 2027'ye kalsın.
- B) Yılsonuna kadar K1–K5 kartlarını sıkıştırıp canlıya alalım. Bu yol test kalitesinden ödün vermeyi gerektirir.
- C) Yılsonunu yok sayıp doğrudan 2027 yol haritasına geçelim.

**Karar 2: Veri saklama modeli**
- A) **(Önerim)** Şimdilik yalnızca cihaz + dosya yedeği (K3). Hesap ve ödeme gerektirmez, ofis kurallarına uyar.
- B) Sunuculu sürüm (hesap, senkron, kısa QR adresi). Hesap açmak ve hizmet seçmek gerektirir; bunun için CEO'nun ayrıca karar vermesi gerekir.

**Karar 3: Kalori modülünün veri kaynağı**
- A) **(Önerim)** Önce TÜRKOMP kullanım koşullarını öğrenelim (K7), karar Ocak ortasında verilsin.
- B) Kullanıcı kendi değerlerini girsin, TÜRKOMP'a bağlı kalınmasın.
- C) Kalori modülünü 2027'nin ikinci yarısına erteleyelim.

**Karar 4: Bu 2 haftanın iş kartları (K1–K8) ve ekip planı**
- A) **(Önerim)** Plan yukarıdaki gibi onaylansın.
- B) CEO öncelik sırasını değiştirsin.

**Karar 5: Canlı sitenin kontrolü**
- Bu ortamdan github.io'ya erişilemiyor. CEO ya canlı siteyi kendisi kontrol etmeli ya da bu oturumun ağ izinlerine `calojemax.github.io` alan adının eklenmesini onaylamalı. Önerim: ağ iznini ekleyelim, çünkü Playwright testlerinin canlı ortamda da çalıştırılması gerekecek.
