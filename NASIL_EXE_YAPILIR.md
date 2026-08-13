# Veresiye Defteri — gerçek bir .exe nasıl alınır

> ⚠️ **ÖNEMLİ:** Bu klasördeki `index.html` dosyasına çift tıklayıp
> doğrudan tarayıcıda (Chrome/Edge) AÇMA. Öyle açarsan normal bir web
> sayfası gibi görünür (adres çubuğu, sekme vb. ile) — çünkü tarayıcı
> üzerinden çalıştırmış olursun. Gerçek masaüstü uygulaması deneyimi
> (kendi penceresi, kendi simgesi, adres çubuğu/sekme YOK) için aşağıdaki
> adımlarla üretilen `.exe` dosyasını çalıştırman gerekiyor.

Ben bu ortamda internete çıkamıyorum, bu yüzden Electron'u indirip senin
yerine derleyemiyorum. Ama aşağıdaki **GitHub yöntemiyle** hiçbir program
kurmadan, tamamen ücretsiz şekilde gerçek bir `.exe` dosyası alabilirsin —
derleme işlemini Microsoft'un/GitHub'ın bulut sunucusu senin yerine yapıyor.

## YÖNTEM 1 — GitHub ile otomatik derleme (kurulum gerektirmez, önerilen)

1. **github.com** adresine git, ücretsiz bir hesap oluştur (yoksa).

2. Sağ üstten **"+" → "New repository"** ile yeni bir depo oluştur.
   İsim olarak örneğin `veresiye-defteri` yaz, "Create repository" de.
   (Public/Private farketmez.)

3. Açılan depo sayfasında **"uploading an existing file"** (veya
   "Add file" → "Upload files") linkine tıkla.

4. Bu klasördeki **tüm dosya ve klasörleri** (index.html, main.js,
   preload.js, package.json, icon.png, icon.ico, `.github` klasörü dahil
   hepsini) oraya sürükleyip bırak. Alt kısımda "Commit changes" butonuna
   bas.

   > Önemli: `.github` klasörünü de mutlaka yüklemelisin — derlemeyi
   > otomatik başlatan dosya onun içinde.

5. Üstteki **"Actions"** sekmesine tıkla. "Veresiye Defteri EXE Derle"
   adında bir işlemin otomatik başladığını göreceksin (birkaç dakika
   sürer). Sarı nokta = çalışıyor, yeşil tik = tamamlandı.

   > Artık iş akışı **iki farklı yöntemi aynı anda** deniyor, biri
   > başarısız olsa bile diğeri genelde çalışır:
   > - **Portable (electron-packager)**: Kurulum gerektirmeyen, içinde
   >   doğrudan çalıştırılabilir `.exe` olan bir klasör.
   > - **Installer (electron-builder)**: Klasik kurulum sihirbazı `.exe`.

6. İşlem bitince (yeşil tik veya sarı ünlem — devam et, önemli değil),
   üzerine tıkla. Sayfanın altında **"Artifacts"** bölümünde şunlardan
   birini ya da ikisini birden göreceksin:
   - `veresiye-defteri-windows-portable` → indir, zip'i aç, içindeki
     **"Veresiye Defteri.exe"** dosyasına doğrudan çift tıkla — kurulum
     gerektirmez, hemen çalışır.
   - `veresiye-defteri-windows-installer` → indir, zip'i aç, içindeki
     kurulum `.exe`'sini çalıştır, program bilgisayarına kurulur.

   İkisi de yoksa (her ikisi de kırmızı çarpı ile bitmişse), işlemin
   üzerine tıklayıp kırmızı adımın altındaki hata mesajını bana
   gönderebilirsin.

7. Hangisi işine geliyorsa onu kullan — ikisi de aynı uygulama, sadece
   dağıtım şekilleri farklı.

Bu yöntemde bilgisayarına Node.js, Electron, hiçbir şey kurman gerekmiyor
— sadece tarayıcı ve bir GitHub hesabı yeterli.

---

## YÖNTEM 2 — Kendi bilgisayarında derleme (Node.js gerektirir)

1. [Node.js](https://nodejs.org) kur (LTS sürüm).
2. Bu klasörde terminal aç, `npm install` çalıştır.
3. Test için: `npm start`
4. Gerçek exe için: `npm run build` → `dist` klasöründe kurulum dosyası
   oluşur.

---

## Notlar

- Veriler uygulamanın kendi yerel deposunda (Chromium localStorage)
  saklanır — kurulan bilgisayarda kalıcı olarak durur.
- Uygulamanın kendi simgesi ve özel başlık çubuğu var; bağımsız bir
  masaüstü programı gibi görünür.
- Giriş ekranı: ilk açılışta "Hesap Oluştur" ile bir kullanıcı adı/şifre
  belirlersin. Uygulamayı her kapatıp açtığında yeniden şifre girmen
  gerekir (oturum hatırlanmaz). Kullanıcı adı ve şifre değişikliği artık
  sol menüdeki **⚙ Ayarlar** penceresinin "Hesap" bölümünden yapılıyor —
  değişiklik için mevcut şifreni onaylaman isteniyor. Bu doğrulama
  tamamen yerel (cihaz üzerinde) çalışır, bir sunucuya bağlı değildir.
- Müşteri bilgilerini düzenleme: bir müşteriyi seçtiğinde, isminin
  yanındaki kalem ikonuyla ismini ve telefonunu güncelleyebilirsin.

## Hatırlatma ve E-posta Bildirimi

Sol menüdeki **⚙ Bildirim Ayarları** üzerinden:

- **Masaüstü bildirimleri**: Vadesi yaklaşan/geçen müşteriler için Windows
  bildirimi gösterir.
- **E-posta bildirimleri**: Aynı listeyi belirlediğin e-postaya gönderir.
  Gmail kullanıyorsan normal şifre çalışmaz — Google hesabında 2 Adımlı
  Doğrulama açıp bir "Uygulama Şifresi" oluşturman gerekir (Google Hesabı
  → Güvenlik → 2 Adımlı Doğrulama → Uygulama Şifreleri). Sunucu:
  `smtp.gmail.com`, Port: `465`.

**Önemli:** Hatırlatmalar ve e-postalar yalnızca uygulama **açıkken**
kontrol edilir (açılışta ve her saat başı).

## Görünüm (Tema)

**⚙ Ayarlar** penceresinin en üstünde **Koyu** / **Açık** tema seçenekleri
var. Seçtiğin an önizleme olarak uygulanır; kalıcı olması için
**Kaydet**'e basman gerekir (Kapat/Vazgeç ile çıkarsan önceki temaya
geri döner).

## Yedekleme

Aynı **⚙ Ayarlar** penceresinde, e-posta bildirimi bölümünün altında:

- **⬇ Şimdi Yedek Al**: Tüm müşteri ve işlem verilerini bir `.json`
  dosyası olarak bilgisayarına indirir.
- **⬆ Yedeği Geri Yükle**: Daha önce aldığın bir yedek dosyasını seçip
  mevcut verilerin yerine yükler (onay ister, geri alınamaz).
- **Otomatik yedekleri e-postaya gönder**: Açtığında, belirlediğin gün
  aralığında (örn. 7 = haftada bir, 15 = 15 günde bir) yedek dosyasını
  otomatik olarak e-postana ekli şekilde gönderir. Bunun için önce
  yukarıdaki e-posta bildirimi bölümündeki SMTP bilgilerini doldurup
  kaydetmen gerekir — aynı hesap kullanılır. "Yedeği Şimdi E-postala"
  ile hemen test edebilirsin.

**Önemli:** Otomatik yedek gönderimi de yalnızca uygulama açıkken
kontrol edilir; kapalıyken arka planda çalışmaz.

## Yazdırma

Sol menüdeki **🖨 Bakiye Raporu Yazdır** ve müşteri ekranındaki yazıcı
ikonu, doğrudan Windows'un yazdırma penceresini açmak yerine önce bir
**PDF önizlemesi** oluşturur ve bilgisayarındaki varsayılan PDF
görüntüleyicide (genelde tarayıcın ya da Adobe Reader gibi bir program)
açar. Böylece yazdırmadan önce sayfayı gerçekten görebiliyorsun — oradan
hem önizleyip hem de kendi yazdırma ayarlarınla (yazıcı seçimi, sayfa
aralığı vb.) yazdırabilirsin.

## Şifremi Unuttum

Hesap oluştururken (Hesap Oluştur ekranında) kullanıcı adı ve şifrenin
yanında bir de **kurtarma kodu** belirlersin. Girişte şifreni
unutursan, "Giriş Yap" ekranındaki **"Şifremi unuttum"** linkine
tıklayıp bu kurtarma koduyla yeni bir şifre belirleyebilirsin.

Kurtarma kodunu daha sonra değiştirmek istersen: **Ayarlar → Hesap**
bölümünden (mevcut şifreni onaylayarak) güncelleyebilirsin.

## Diğer Yeni Özellikler

- **İşlem düzenleme**: İşlem tablosundaki her satırın yanında artık bir
  kalem ikonu var — tutar, tarih, açıklama veya vadeyi kaydı silmeden
  düzeltebilirsin.
- **Bakiyeye göre sıralama**: Sol menüdeki açılır listeden müşterileri
  isme göre ya da en çok borcu olandan en aza doğru sıralayabilirsin.
- **CSV dışa aktarım**: "⬇ CSV Olarak İndir" (tüm bakiyeler) ve müşteri
  ekranındaki indirme ikonu (o müşterinin işlem geçmişi) ile Excel'de
  açılabilir dosyalar üretebilirsin.
- **Mini gösterge paneli**: Sol üstte toplam müşteri sayısı ve vadesi
  geçmiş müşteri sayısı görünüyor.
- **Güvenlik kopyası**: Bir yedek geri yüklemeden önce mevcut veriler
  otomatik olarak indirilir; "🛟 Son Güvenlik Kopyasına Dön" ile
  yanlışlıkla geri yükleme yaparsan eski haline dönebilirsin.
- **Özel onay pencereleri**: Windows'un çirkin sistem kutuları yerine,
  uygulamanın kendi tasarımına uygun onay/uyarı pencereleri kullanılıyor.
- **Şifre göster/gizle**: Tüm şifre alanlarında (👁) simgesiyle yazdığını
  görebiliyorsun.

## Lisanslama

Uygulama ilk kurulduğunda otomatik olarak **1 yıllık** ücretsiz kullanım
süresi başlar (herhangi bir işlem yapmana gerek yok). Süre dolduğunda
uygulama kilitlenir ve devam etmek için bir **lisans anahtarı** ister.

Lisans anahtarları da yıllık geçerlidir — bir anahtar girildiğinde,
girildiği tarihten itibaren 1 yıl daha kullanım hakkı tanır.

**Saat/tarih değiştirme korumalı:** Uygulama, bilgisayarda gördüğü en
ileri tarihi kendi içinde hatırlar. Biri deneme süresini uzatmak için
sistem saatini geriye alsa bile, uygulama bunu fark eder ve daha önce
gördüğü tarihten geriye gitmez — yani bu klasik yöntemle süre sıfırlanamaz.

### Lisans anahtarı nasıl üretilir (senin için, satıcı/geliştirici)

Proje klasöründeki `lisans-uret.js` dosyası uygulamanın bir parçası
DEĞİLDİR — sadece senin yeni lisans anahtarı üretmen içindir (paketleme
sırasında zaten dışlanır, kurulan uygulamanın içine girmez).

Node.js kurulu bir bilgisayarda, proje klasöründe:

```
node lisans-uret.js
```

çalıştırdığında 1 yıl geçerli yeni bir anahtar üretir (ekrana yazdırır).
30 gün gibi farklı bir süre istersen:

```
node lisans-uret.js 30
```

Üretilen anahtarı (örn. `VRSY-N6NKV4PV-4E72D924`) müşteriye ver. O da
uygulama içinde **Ayarlar → Lisans** bölümüne yapıştırıp
"Anahtarı Kaydet" ile etkinleştirebilir — ya da süre dolduğunda çıkan
kilit ekranına girebilir.

**Güvenlik notu:** Bu, sunucu gerektirmeyen basit bir offline lisans
sistemidir — anahtar doğrulaması uygulamanın kendi içinde (index.html)
yapılır. `index.html` içindeki `LICENSE_SECRET` değeri ile
`lisans-uret.js` içindeki değer birebir aynı olmalı. İstersen bu değeri
kendi gizli bir metinle değiştirebilirsin (ikisinde de aynı anda).
Teknik olarak meraklı biri uygulamanın kodunu okuyup bu sistemi atlatma
yolu bulabilir — tam güvenli bir DRM değildir, ama günlük kullanım için
pratik bir çözümdür.
