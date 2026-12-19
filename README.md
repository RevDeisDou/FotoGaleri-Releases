# FotoGaleri

FotoGaleri, Windows 10 ve Windows 11 (x64) için yerel çalışan, Türkçe ve İngilizce destekli bir fotoğraf ve ekran görüntüsü yöneticisidir. Kurulum sihirbazını veya taşınabilir EXE’yi seçebilirsin.

[**Windows x64 için son sürümü indir**](https://github.com/RevDeisDou/FotoGaleri-Releases/releases/latest) · [Güncellemeler](#güncellemeler) · [Klavye kısayolları](#klavye-kısayolları)

## İlk kullanım

1. [Kurulum sihirbazını indir](https://github.com/RevDeisDou/FotoGaleri-Releases/releases/latest/download/Setup.exe) ve **Setup.exe** dosyasını aç. Kurulum yalnızca mevcut Windows hesabına yapılır.
2. Türkçe veya İngilizce seç. İstersen masaüstü kısayolu ve **FotoGaleri ile aç** sağ tık komutu ekle. Windows 11’de bu komut **Daha fazla seçenek göster** altında bulunabilir.
3. Uygulamayı Başlat menüsünden aç. FotoGaleri, Resimler ve Ekran Görüntüleri klasörlerini tarar. Başka bir klasör eklemek için sol menüdeki **Ekle** düğmesini kullan.

**Taşınabilir kullanım** için sürüm sayfasındaki sürüm numaralı EXE’yi ayrı bir kişisel klasöre indirip açabilirsin. Sağ tık komutu için kurulum sihirbazını bir kez çalıştırman gerekir. Uygulama dilini **Ayarlar → Görünüm → Dil** bölümünden değiştirebilirsin.

## English

[Download Setup.exe](https://github.com/RevDeisDou/FotoGaleri-Releases/releases/latest/download/Setup.exe) for Windows 10/11 x64. Choose English and optionally enable the desktop shortcut and **Open with FotoGaleri**. On Windows 11, check **Show more options**. Alternatively, download the versioned EXE from the latest release for portable use. Use **Settings → Appearance → Language** to switch languages.

Photos and OCR text stay on your computer. Manage background indexing in **Settings → Search**. **Settings → Updates** lets you check for signed updates without a GitHub account, review changes and prepare a bug report. Reports are public. Review the text and remove personal information before submitting on GitHub. The updater keeps one previous verified release in the same folder and sends older recognized builds to the Recycle Bin.

## Hata bildirimi ve yenilikler

**Ayarlar → Güncellemeler** altında **Hata bildir** bölümünde sorununu yaz, metni kopyala ve GitHub sayfasına yapıştır. Göndermek için GitHub oturumu gerekir. Bildirim herkese açıktır. Kişisel bilgi ekleme. Güncelleme notlarını aynı bölümde **Yenilikler** ile tekrar açabilirsin.

Yeni sürüm açıldığında aynı klasördeki bir önceki doğrulanmış sürüm tutulur. Daha eski, adı ve SHA-256 özeti tanınan sürümler Geri Dönüşüm Kutusu’na taşınır.

### Öne çıkan özellikler

- **Galeri ve canlı izleme:** Dosya veya klasör belirtmeden açıldığında Ekran Görüntüleri sekmesini gösterir. PNG, JPG, JPEG, WebP, BMP, GIF, ICO, TIF, TIFF, HEIC, HEIF ve AVIF dosyalarını destekler. Son üç biçim için Windows’ta ilgili kod çözücülerin kurulu olması gerekir.
- **Ekran yakalama:** **Ekran al** ile tam ekran, **Alan seç** ile seçtiğiniz bölgenin görüntüsünü PNG olarak kaydedip panoya kopyalar. Saat simgesi yakalamayı 3 saniye geciktirir.
- **Düzenleme ve sansürleme:** Döndürme, kırpma, çizim, ok, metin ekleme, **Karart** ve **Mozaik** araçlarını sunar (açık görsel başına en fazla 48 geri/ileri alma adımı).
- **Yerel metin tanıma (OCR) ve arama:** Tek arama kutusundan (**Ctrl + F**) dosya adı, tarih, tür ve görsel içindeki metinlerde arama yapabilirsiniz.
- **Araçlar:** Birebir kopyaları bulma (**Aynı görseller**), PNG/JPEG/kayıpsız WebP biçim dönüştürme ve EXIF/konum bilgisi temizlenmiş `_temiz.png` kopyası oluşturma.

## Windows SmartScreen ve kaynak doğrulama

Yeni yayımlanan veya ticari kod imzalama sertifikasıyla imzalanmamış taşınabilir EXE dosyalarında Windows SmartScreen **"Windows bilgisayarınızı korudu" / "Bilinmeyen yayımcı"** uyarısı gösterebilir.

Çalıştırmadan önce kaynağı şu şekilde doğrulayın:

1. Dosyayı yalnızca [https://github.com/RevDeisDou/FotoGaleri-Releases/releases/latest](https://github.com/RevDeisDou/FotoGaleri-Releases/releases/latest) sayfasından indirdiğinizi ve dosya adının `Setup.exe` veya `FotoGaleri-vX.Y.Z.exe` biçiminde olduğunu kontrol edin.
2. PowerShell'de indirilen dosyanın SHA-256 özetini hesaplayıp aynı sürümdeki `SHA256SUMS.txt` dosyasıyla karşılaştırın:

   ```powershell
   Get-FileHash .\FotoGaleri-vX.Y.Z.exe -Algorithm SHA256
   ```

3. Beklenmeyen bir kaynaktan gelen veya özeti eşleşmeyen dosyayı çalıştırmayın.

## Güncellemeler

FotoGaleri v1.7.0 ve sonraki sürümler açılışta yeni sürümleri otomatik denetler. Uygulama imzalı sürüm bilgisini doğrular ve daha yeni bir sürüm varsa indirir. Dosyanın boyutunu ve SHA-256 özetini denetler. **Onay verene kadar açık sürümünüzü kullanmaya devam edersiniz.**

- **Ayarlar → Güncellemeler** bölümünden otomatik indirmeyi kapatabilir veya **Güncellemeleri denetle ve indir** ile elle kontrol edebilirsiniz. Bir klasör yolu vererek açtığınız geçici oturumlarda güncelleme kapalıdır.
- İndirme tamamlandığında **sürümü aç ve yeniden başlat** düğmesine basın. Dosya tekrar doğrulanır. Yeni pencere açıldığında eski sürüme işaret eden Masaüstü ve Başlat menüsü `FotoGaleri.lnk` kısayolları güncellenir.
- Uygulama dosyayı önce mevcut sürümün yanına, burada kayıt yapamazsa `%LOCALAPPDATA%\Programs\FotoGaleri` altına kaydeder. Eski dosya korunur. Gerekirse eski EXE’yi açarak geri dönebilirsiniz.

**v1.6.0 ve önceki sürümlerden geçiş** için eski güncelleme kanalına erişiminiz yoksa yukarıdaki ilk kullanım adımlarını bir kez uygulayın ve varsa kısayolunuzu yeni dosyaya yönlendirin. Aynı Windows hesabındaki ayarlar ve OCR kayıtları korunur.

## Yerel OCR ve ilgili ayarlar

Metin tanıma, **Windows'un yerel OCR motoru** kullanılarak tamamen bu bilgisayarda yapılır:

- Türkçe OCR dil paketi kuruluysa öncelikle o kullanılır. Değilse Windows profil dillerinden veya kurulu başka bir OCR dil paketinden yararlanılır. Kurulu hiç OCR dili yoksa Windows **Ayarlar → Zaman ve Dil → Dil ve Bölge** bölümünden bir dil paketi yükleyin.
- Küçük, bulanık veya eğik yazılar hatalı okunabilir.

**Ayarlar → Arama** bölümündeki seçenekler:

- **Görselde metin arama (OCR)** *(normal açılışta varsayılan: açık)*: Kapatırsanız arka plan taraması da durur. Kayıtlı metinler silinmez. Dosya adı, tarih ve tür araması ile elle metin kopyalama (**Ctrl + Shift + C**) çalışmaya devam eder.
- **İzlenen klasörleri arka planda tara** *(normal açılışta varsayılan: açık. Klasör yoluyla açılan geçici oturumda: kapalı)*: Uygulama açıkken yeni veya değişmiş yerel görseller sırayla taranır. Büyük arşivlerde ilk tarama zaman alabilir. **Duraklat** / **Devam et** ile sırayı geçici olarak durdurup sürdürebilir veya seçeneği kapatabilirsiniz.
- **Arama vurguları ve metin seçme:** Bir arama sonucunu açtığınızda eşleşen kelimeler sarı renkle vurgulanır (**Vurgu** düğmesiyle açıp kapatabilirsiniz. Konum belirlenemezse **Vurgu yok** görünür). **Metin seç** (**Ctrl + T**) ile görsel üzerinden kelime seçip düzenleyerek kopyalayabilirsiniz.
- **OCR kayıtlarını sil… → Kayıtları sil:** Fotoğraflarınıza dokunmadan kayıtlı tüm OCR metinlerini siler ve OCR araması ile otomatik taramayı kapatır.

## Klavye kısayolları

### Galeri

| Kısayol | İşlev |
| --- | --- |
| `Ctrl + F` | Arama kutusuna geç (dosya adı, tarih, tür ve görseldeki metin) |
| `Ctrl + ,` | Ayarları aç |
| `Ctrl + B` | Sol menüyü gizle / göster |
| `Ctrl + fare tekerleği` | Küçük resim boyutunu değiştir (120–280 px) |

### Görüntüleyici

| Kısayol | İşlev |
| --- | --- |
| `←` / `→` | Önceki / sonraki görsel |
| `F11` veya çift tık | Tam ekranı aç / kapat (`Esc` de tam ekrandan çıkar) |
| `Ctrl + T` | Görsel üzerinde metin seç |
| `Ctrl + Shift + C` | Kaynak görseldeki tüm metni panoya kopyala (OCR) |
| `Ctrl + C` | Düzenlenmiş görseli panoya kopyala (`Metin seç` penceresinde seçili metni kopyalar) |
| `E` | Düzenleme çubuğunu aç / kapat |
| `R` | Saat yönünde döndür |
| `F` | Favoriye ekle / çıkar |
| `I` | Görsel bilgileri ve EXIF panelini aç / kapat |
| `Delete` | Geri Dönüşüm Kutusu'na gönder (onay ister) |
| `Ctrl + Z` | Son düzenleme adımını geri al |
| `Ctrl + Y` / `Ctrl + Shift + Z` | İleri al |
| `+` / `-` / `0` | Yakınlaştır / uzaklaştır / pencereye sığdır |
| `Esc` | Etkin aracı veya düzenleme çubuğunu kapatır, ardından galeriye döner |

### Alan seç (bölgesel ekran görüntüsü)

| Kısayol | İşlev |
| --- | --- |
| `Esc` veya sağ tık | Kaydetmeden çık |

## Gizlilik ve veri güvenliği

- **Ağ kullanımı:** Fotoğraflarınız, ekran görüntüleriniz, arama kelimeleriniz ve OCR kayıtlarınız hiçbir sunucuya veya GitHub'a gönderilmez. İnternet bağlantısı yalnızca otomatik güncelleme açıksa veya siz elle denetim başlattığınızda yeni sürüm bilgisini ve EXE dosyasını indirmek için kullanılır.
- **Yerel veri konumları:** Tercihler `%APPDATA%\FotoGaleri` klasöründe tutulur. Şifreli OCR arama kayıtları ve küçük resim önbelleği `%LOCALAPPDATA%\FotoGaleri` klasöründe saklanır.
- **Yerel şifreleme:** Kayıtlı OCR metinleri Windows hesabınıza bağlı DPAPI ile şifrelenir. Fotoğraflar bu veritabanına kopyalanmaz ve arama kelimeleri kaydedilmez.
- **Bulut dosyaları:** OneDrive gibi hizmetlerde yalnızca bulutta bulunan (çevrimiçi) dosyalar, otomatik indirme tetiklenmeden arka plan taramasında atlanır.
- **Pano yedeği:** **Ayarlar → Klasörler ve pano → Panoya gelen görselleri otomatik kaydet** seçeneği varsayılan olarak **kapalıdır**.
- **Dosya güvenliği:** Orijinal görsellere yazılmaz. Düzenlemeler, biçim dönüşümleri ve EXIF temizleme işlemleri mevcut dosyaların üzerine yazmadan yeni dosya üretir. Silme işlemi onay ister ve yalnızca Geri Dönüşüm Kutusu üzerinden yapılır (OneDrive ile eşitlenen klasörlerdeki silmelerin diğer cihazlara yansıyabileceğini göz önünde bulundurun).
- **Sansürleme ve EXIF temizleme:** Hassas bilgiler için piksellerin ayrıntı bırakabileceği **Mozaik** yerine alanı tamamen örten **Karart** aracını tercih edin. Görselde maske varken özgün dosyayı sürükleme, kaynak metin seçimi/kopyalama, biçim dönüştürme ve EXIF temizleme devre dışıdır. **EXIF ve konumu temizle…** (`_temiz.png`) meta verileri aktarmaz. Ancak dosya adı veya görüntüde yer alan bilgiler kişisel veri içerebilir.

## Üçüncü taraf bileşenleri

Her sürümde bileşen listesi ve lisans metinleri `THIRD-PARTY-NOTICES.txt` dosyasında bulunur.
