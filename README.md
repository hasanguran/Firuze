# Firuze — ikas Studio theme

![Firuze](images/kapak.png)

Kozmetik mağazaları için bir ikas teması. Bu sayfada temanın **öne çıkan kurguları** görsellerle anlatılıyor: editörde ya da panelde yaptığın ayarın sitede nasıl göründüğü.
*A beauty store theme for ikas. This page shows the key setups: what you do in the editor or admin panel, and what happens on the site.*

**Temayı satın al / Get the theme:** https://themes.ikas.com/tr/temalar/e292b6a9-4ac6-4b3c-9641-1822f0d63819

**Canlı önizleme / Live preview:** https://dev-firuze.ikas.shop

> Glow Günlüğü, Gerçek Yüzler, ürün sayfası ve sepet görsellerinin alt kısmında o bölümün **editör paneli** çizili. Tablolardaki numaralar, editör kısmındaki koyu renkli işaretlerdir.
> *The lower part of the Glow Diary, Real Faces, product page and cart images shows the editor panel. Table numbers match the dark markers there.*

Editör adları Türkçe editörde görünen adlardır; parantez içinde İngilizce editördeki adı var.
*Section names are shown as they appear in the Turkish editor, with the English name in brackets.*

---

## 1. Glow Günlüğü · Glow Diary

Temanın en önemli özelliği. Galeri bir Instagram ızgarasına benzer. Fotoğrafa tıklanınca fotoğraf büyük açılır ve her ürünün üzerinde bir nokta olur. Alıcı tonunu ya da boyutunu seçip fotoğraftaki bütün ürünleri tek seferde sepete ekler.
*A photo grid that sells. Each product in a photo has a dot, and the shopper can add every product at once.*

![Glow Günlüğü: fotoğraf açılır, noktalar ürünleri gösterir](images/glow-gunlugu.gif)

![Glow Günlüğü](images/glow-gunlugu.jpg)

**Editörde:** Ana sayfa › **Alışveriş Galerisi** (Shoppable Gallery) bölümü › Gönderiler › Gönderi ekle. Her gönderinin içine ürünler eklenir (Galeri Ürünü).

![Glow Günlüğü editörde](images/glow-gunlugu-editor.jpg)

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Gönderi › Büyük Kart (2x2)` ve `Büyük Kartın Konumu` | Izgaradaki büyük fotoğraf, solda ya da sağda |
| 2 | `Gönderi › Ürünler (istediğin kadar)` | Fotoğraftaki ürünler ve yandaki ürün listesi |
| 3 | `Ürün › Masaüstü Nokta Yatay (soldan %)` ve `Masaüstü Nokta Dikey (yukarıdan %)` | Noktanın fotoğraftaki yeri. "Mobilde Farklı Konum Kullan" açılırsa telefon için ayrı yer verilir. |

Demo ana sayfada aynı bölüm üç kez kullanılıyor: Glow Günlüğü, Bakım Rutini ve Renk Günlüğü.
*The same section is used three times on the demo home page.*

---

## 2. Gerçek Yüzler · Real Faces

Kısa videolar, ürünleri hemen altında. Kartın üzerine gelince video sessiz oynar. Dokununca sesli olarak tam ekran açılır, ürünler tek tek ya da hepsi birlikte sepete eklenir. Video küçültülürse köşede oynamaya devam eder.
*Short videos with their products. Full screen on tap, then a mini player in the corner.*

![Gerçek Yüzler: önizleme, tam ekran, küçük oynatıcı](images/gercek-yuzler.gif)

![Gerçek Yüzler](images/gercek-yuzler.jpg)

**Editörde:** Ana sayfa › **Video Karuseli** (Video Carousel) bölümü › Videolar › Video ekle (Video Kartı). Video dosya olarak yüklenir; yüklü video yoksa mp4 adresi yazılır.

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Video › Kullanıcı Adı` ve `Başlık` | Videonun üstündeki hesap adı ve başlık |
| 2 | `Video › Videodaki Ürünler (istediğin kadar)` | Videonun altındaki ürünler |
| 3 | `Video › Videodaki Ürün Kartı Düzeni` | Ürün kartları dikey ya da yatay |
| 4 | `Video › Hepsini Sepete Ekle Butonu` | Bütün ürünleri ekleyen buton |

Küçük oynatıcının köşesi `Küçük Oynatıcı Konumu` ayarından seçilir.

---

## 3. Ürün sayfası · Product page

Tonlar renk noktalarıyla, boyutlar kutularla seçilir. "Rehberi gör" ton tablosunu ve kıvam çubuğunu açar. Teslimat satırı günlük son sipariş saatine kadar geri sayar. Sticky bir çubuk fiyatı ve sepete ekle butonunu ekranda tutar.
*Shade dots, a shade guide, a texture scale, a delivery countdown and a sticky bar.*

![Ürün sayfası](images/urun-sayfasi.jpg)

**Editörde:** Ürün sayfası › **Ürün Detayı** (Product Detail) › Teslimat ve Gelişmiş Ayarlar.

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Teslimat › Hızlı Kargo Satırı` | Yıldız arasındaki kelime kalın olur: `*Yarın*` → YARIN |
| 2 | `Teslimat › Geri Sayım Metni` ve `Gelişmiş Ayarlar › Son Sipariş Saati` | Son sipariş saatine kadar geri sayım (demo: 16:00) |
| 3 | `Teslimat › Teslimat Süresi Satırı` ve `Ücretsiz Kargo Satırı` | Düz metin satırlar |
| 4 | `Teslimat › Tahmini Teslimat ({date})` ve `Gelişmiş Ayarlar › Tahmini Teslimat Gün Sayısı` | Gün sayısından hesaplanan tarih |
| 5 | `Teslimat › İade Satırı` | İade penceresini açan satır |

**Panelde (ürün özel alanları):** Ürün Detayı hangi özel alanı okuyacağını editörde seçer. Seçilmezse aşağıdaki adlarla aranır.

| Özel alan | Biçim | Sitede |
|---|---|---|
| `Neden seveceksin` | Metin, her satır `Başlık: açıklama` | "Neden seveceksin" açılır kutusu |
| `Kıvam` | Seçenekli alan | Kıvam çubuğu (seçenekler editördeki "Kıvam çubuğu etiketleri" ile aynı olmalı) |
| `Kıvam özeti` | Metin | Kıvam çubuğunun altındaki cümle |
| `İçerik (INCI)` | Metin | İçerik açılır kutusu |
| `Ton rehberi` ya da `Hacim rehberi` | Tablo | "Rehberi gör" penceresindeki tablo |
| `Yorum özeti` | Metin | Yorum özeti kartındaki metin |

Varyantlar: ton için renk kodlu seçenek renk noktası olur, hacim kutu olarak görünür.

---

## 4. Sepeti büyüten kurgular · Bigger baskets

Ürün eklenince "Sıklıkla birlikte alınanlar" penceresi açılır. Sepette ücretsiz kargo çubuğu, paket içeriği, her ürün için ayrı kampanya satırı, indirim kodu formu ve "Sonra al" var.
*Often bought together, a free shipping bar, bundle contents, campaign lines, a coupon form and save for later.*

![Sepeti büyüten kurgular](images/sepeti-buyutenler.jpg)

**Editörde:** Sepet sayfası › **Sepet Sayfası** (Cart Page) › Kargo ve Özet. Sepete eklendi penceresi: **Üst Menü** (Header) › Sepete Eklendi Penceresi.

| # | Editörde | Sitede |
|---|---|---|
| 1 | `Kargo › Ücretsiz Kargo Eşiği (₺)`, `Kargoya Kalan ({amount})`, `Ücretsiz Kargo Kazanıldı` | Kendi kendine dolan kargo çubuğu (demo: 750 ₺) |
| 2 | `Özet › Kampanya Satırı` ve `Kampanya Kodu` | Kod kutusunun üstündeki kampanya satırı (demo: FIRUZE20) |
| 3 | `Özet › Kargo Değeri` ve `KDV Notu` | Özet satırlarının metinleri |

**Panelde:** paketler ikas paneldeki paket ürünlerden, "Birlikte al" kartı cross-sell teklifinden, sepet satırlarındaki indirim adları kampanyalardan ve kuponlardan gelir.

---

## 5. Header

Görselli mega menü, kategori ve ürün gösteren arama paneli, ücretsiz kargo çubuklu mini sepet, hesap paneli ve son gezilenler.
*Mega menu, search panel, mini cart, account panel and recently viewed.*

![Header](images/header.jpg)

**Editörde:** **Üst Menü** (Header). Gruplar: Marka, Departmanlar, Kategori Menüsü, Duyuru Şeridi, Arama, Hesap Paneli, Mini Sepet, Son Gezilenler, Dil ve Bölge, Mobil Menü, Sepete Eklendi Penceresi. Mega menü sütunları Üst Menü Bağlantısı, arama sütunları Arama Sütunu, menü kartları Üst Menü Kartı alt öğeleriyle eklenir.

---

## 6. Ana sayfa bölümleri · Home page sections

Ana sayfada header ile footer arasında 14 bölüm var. Sıraları editörde sürükleyerek değiştirilebilir.
*14 sections between the header and the footer; drag to reorder in the editor.*

![Ana sayfa](images/ana-sayfa.jpg)

### Hero ve ürün slider'ları · Hero and product sliders

![Hero ve slider'lar](images/hero-ve-sliderlar.jpg)

| Bölüm | Editörde öne çıkan ayar |
|---|---|
| **Ana Slayt** (Hero Slider) › Ana Slayt Kartı | Masaüstü / Mobil Görseli, Kampanya Kodu (kalın), Alt Şerit, Karartma (%), Otomatik Oynat, Geçiş Süresi (sn) |
| **Ürün Slaytı** (Product Slider) | Ürünler, Masaüstünde Görünen Kart, Mobilde Görünen Kart, Yerleşim, Tümünü Gör Bağlantısı |
| Ürün Slaytı › Ürün Sekmesi | Sekme Adı, Işıltı İkonu Göster, Ürünler |

### Koleksiyon listesi · Collection list

Aynı bölümün üç görünümü var: büyük kartlardan bir satır, küçük kartlar ve mozaik.
*One section, three looks: a row, small cards and a mosaic.*

![Koleksiyon listesi](images/koleksiyon-listesi.jpg)

| Görünüm | Editörde öne çıkan ayar |
|---|---|
| Satır | Masaüstü Yerleşimi, Masaüstünde Görünen Kart, kartta Etiket ve Bağlantı |
| Küçük kart | Masaüstü En-Boy Oranı, Mobil Yerleşimi, Mobilde Görünen Kart |
| Mozaik (Koleksiyon Kartı) | Masaüstü Kaç Sütun Kaplasın, Masaüstü Kaç Satır Kaplasın, Mobil Sıra (0 = olduğu gibi), Etiket Konumu |

### Banner'lar ve footer · Banners and footer

![Banner'lar ve footer](images/banner-ve-footer.jpg)

| Bölüm | Editörde öne çıkan ayar |
|---|---|
| **Editoryal Banner** (Editorial Banner) | Yerleşim, Masaüstü / Mobil Görseli, Masaüstü Videosu (opsiyonel), Başlık Yazı Tipi, Karartma (%) |
| **Promosyon Banner** (Promo Banner) | Başlık, Buton Metni, Masaüstünde Göster, Mobilde Göster |
| **Alt Bilgi** (Footer) | Link Kolonları, Bülten, Bülten Rıza Metni, Sosyal Medya Bağlantıları |

### Bütün bölümler · Every section

Temada 20 bölüm ve 11 alt öğe var. Her bölümün metni, rengi ve görsel oranı editörden değişir.
*20 sections and 11 child parts; every text, color and image ratio is in the editor.*

![Bütün bölümler](images/butun-bolumler.jpg)

---

## 7. Kategori ve diğer sayfalar · Category and other pages

Kategori sayfasında görselli alt kategori slider'ı, filtreler, sıralama ve rozetler var.
*Subcategory slider, filters, sorting and badges.*

![Kategori sayfası](images/kategori.jpg)

**Editörde:** Kategori sayfası › **Kategori Listesi** (Category List). Filtreler ikas paneldeki ürün filtrelerinden gelir.

**Panelde (ürün etiketleri):**

| Etiket | Sitede |
|---|---|
| `rozet:Fırsat` | Kartta kesik köşeli FIRSAT şeridi (yüzde rozeti gizlenir) |
| `rozet:…` (ör. `rozet:Yeni`, `rozet:Lüks`) | Görselin sol altında küçük etiket |

![Yardım, takip ve bilgi](images/yardim-ve-takip.jpg)

**Yardım Merkezi** (Help Center), **Sipariş Takibi** (Order Tracking) ve **Bilgi Sayfası** (Info Page) ayrı bölümlerdir. Sipariş takibinde üye olmayan alıcı sipariş numarası ve e-postayla siparişini bulur.
*Help center, guest order tracking and plain information pages.*

![Blog, iletişim ve 404](images/blog-iletisim-404.jpg)

**Blog Ana Sayfa**, **Blog Yazısı**, **İletişim Sayfası** ve **Sayfa Bulunamadı** (404) da hazır bölümlerdir.
*Blog home, blog post, contact and 404 sections are ready too.*

---

## 8. Tasarım sistemi · Design system

Siyah-beyaz arayüz, sıcak tonlu ürün fotoğraflarını öne çıkarır. Sitede tek font kullanılır. Her bölüm metinlerinin boyutunu, kalınlığını ve rengini masaüstü ve telefon için ayrı ayarlayabilir.
*A black and white interface, one site font and per-section text styles for desktop and phone.*

![Tasarım sistemi](images/tasarim-sistemi.jpg)

**Editörde:** Stil › Renkler, Yazı tipleri ve Renk şemaları. Bölümlerin kendi yazı ayarları "Yazı Stilleri" grubundadır.

---

## 9. Mobil · Mobile

Telefonda da aynı akış çalışır. Ürün sayfasında header'ın altında teslimat şeridi, galeride fotoğrafın altında ürünleri var.
*The same flow on the phone.*

![Mobil](images/mobil.jpg)

---

Tasarım ve kod: Hasan Güran · Lisans: CC BY 4.0 (yalnız bu rehber ve görseller)
*Design and code: Hasan Güran · License: CC BY 4.0 (this guide and its images only)*
