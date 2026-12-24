<p align="center"><img src="docs/gorseller/ana-sayfa.png" alt="ToolBridge ana sayfası: yazdırma, transfer, dönüştürme ve PDF birleştirme" width="860"></p>

**Türkçe** · [English](README.en.md)

# ToolBridge: şirket içi yazdırma, belge dönüştürme ve dosya transferi

Windows için geliştirilmiş masaüstü uygulaması. Word, Excel, PowerPoint, PDF ve görselleri **yazdırır, dönüştürür, birleştirir ve yerel ağda gönderir**. Belgeler buluta yüklenmez. Kurum adı ve destek bilgileriyle her şirkete uyarlanır.

**[Tanıtım sayfası](https://tolgademiirel.github.io/ToolBridge/)** · **[Demo ve kurulum talebi](#demo-ve-kurulum-talebi)** · **[Kurulum kılavuzu](docs/KURULUM.md)**

> Bu repo tanıtım amaçlıdır. Kaynak kod ve ilk kurulum paketi burada yer almaz. Releases bölümündeki `.paket` dosyaları şifrelidir; yalnızca kurulu ToolBridge'in **Güncelle** düğmesi içindir.

## Neden ToolBridge?

| Avantaj | Ne kazandırır? |
|---|---|
| **Tek program** | Yazdırma, dönüştürme, PDF birleştirme ve dosya gönderme için ayrı programlar aramazsınız. |
| **Marka yazılımı ve sürücü gerekmez** | Ağ yazıcısını adı ve IP adresiyle ekleyip yazdırırsınız. Windows'taki yazıcılar da aynı ekrandadır. |
| **Office kurulu olmasa da çalışır** | Word, Excel ve PowerPoint dosyalarını Microsoft Office olmadan yazdırır ve dönüştürür. |
| **Belgeler şirkette kalır** | Dönüştürme bilgisayarın kendisinde yapılır. Belgeleri internetteki dönüştürme sitelerine yüklemeniz gerekmez. |
| **İnternet olmadan da kullanılır** | Yazdırma ve dönüştürme için internet, transfer için yalnızca şirket ağı yeterlidir. |
| **E-posta ek sınırına takılmaz** | Tek seferde 50 MB'a kadar dosya, hızlı bir şirket ağında yaklaşık 5 saniyede ulaşır. |
| **Arada başka hizmet yok** | Dosya e-posta sunucusuna veya buluta uğramadan doğrudan alıcının bilgisayarına gider. |
| **Toplu işlem** | Farklı türde birçok dosyayı tek seferde yazdırır veya dönüştürür. |
| **Taranmış belgeden metin** | Görseldeki yazıyı tanır, yeniden yazma işini azaltır. |
| **Şirketinize göre açılır** | Kurum adı ve destek bilgileri tek dosyayla ayarlanır, toplu dağıtılabilir. |
| **Türkçe arayüz** | Menüler ve uyarılar Türkçedir. |

## Tüm yazıcılar için tek uygulama

Çalışanların her yazıcı markası için ayrı program kurması gerekmez. Yazıcı Windows'a tanımlı değilse adını ve IP adresini yazmak yeterlidir; ToolBridge belgeyi sürücü olmadan doğrudan yazıcıya gönderir. Windows'a tanımlı yazıcılar da markası ne olursa olsun aynı listede görünür.

```mermaid
flowchart LR
    U([Çalışan]) --> T[ToolBridge]
    T -->|Windows'taki yazıcı| W[Windows sürücüsü]
    T -->|yalnızca ad ve IP| D[Doğrudan ağ, sürücüsüz]
    W --> A[A marka yazıcı]
    W --> B[B marka yazıcı]
    D --> C[C marka yazıcı]
```

> Sürücüsüz yazdırma için ağ yazıcısının IPP desteklemesi gerekir. Kullanıcı kodu isteyen veya USB ile bağlı yazıcılar Windows'a kurulmalıdır. Renk ve çift taraf gibi seçenekler yazıcının desteğine bağlıdır.

## Neler yapar?

| | Özellik | Ayrıntı |
|---|---|---|
| 🖨️ | **Yazdır** | Word, Excel, PowerPoint, PDF ve görsel. Renk, taraf, kopya, kâğıt, yön, ölçek ve sayfa aralığı seçimi |
| 🔁 | **Dönüştür** | ProConvert motoruyla 14 belge ve 12 görsel biçimi arasında dönüştürme, görselden metin tanıma (OCR) |
| 📎 | **PDF birleştir** | Birden fazla PDF'i seçilen sırayla tek dosyada toplar |
| 📤 | **Transfer** | Aynı ağdaki ToolBridge kullanıcılarına, tek seferde 50 MB'a kadar |
| 🕘 | **Geçmiş** | Yapılan işlemleri arama ve süzme |

| Yazdırma | Dönüştürme |
|---|---|
| ![Yazdırma ekranı](docs/gorseller/yazdir.png) | ![Dönüştürme ekranı](docs/gorseller/donustur.png) |
| **Transfer** | **Destek (kurum.json ile)** |
| ![Transfer ekranı](docs/gorseller/transfer.png) | ![Destek ekranı](docs/gorseller/destek.png) |

## ProConvert: ToolBridge'in kendi dönüştürme motoru

Dönüştürme, ToolBridge için geliştirilen **ProConvert** ile yapılır. Belgeyi kendi okur, sayfayı kendi dizer ve hedef dosyayı kendi yazar; arka planda başka bir ofis programı çalıştırmaz.

| İşlev | Ne yapar? |
|---|---|
| **Belge** | DOC, DOCX, ODT, RTF, TXT ve HTML arasında; yazı biçimi, tablo ve resimlerle |
| **Tablo** | XLS, XLSX, ODS ve CSV arasında; formül, kenarlık, birleşik hücre ve sayı biçimiyle |
| **Sunu** | PPT, PPTX ve ODP arasında |
| **PDF'e çevirme** | Bütün Office biçimleri, HTML ve görseller; üstbilgi, altbilgi ve sayfa düzeniyle |
| **PDF'den geri çevirme** | Word'e düzenlenebilir yazı ve tablo, Excel'e hücrelere ayrılmış tablo, PowerPoint'e düzenlenebilir kutular |
| **Türler arası** | Excel'den Word'e, Word'den PowerPoint'e, sunudan belgeye |
| **Görsel** | JPG, PNG, BMP, GIF, TIFF, ICO, WEBP, SVG, AVIF ve TGA arasında; belgenin ilk sayfasından görsel |
| **Metin tanıma** | Taranmış PDF ve görseldeki yazıyı Windows'un OCR özelliğiyle okur |

### Diğer çözümlerden farkı

| | ProConvert (ToolBridge) | Çevrim içi dönüştürme siteleri | Masaüstü ofis paketleri |
|---|---|---|---|
| Belge nerede işlenir? | Kendi bilgisayarınızda | Hizmetin sunucusunda | Kendi bilgisayarınızda |
| İnternet gerekir mi? | Hayır | Evet | Dönüştürme için genellikle hayır |
| Ek program gerekir mi? | Hayır, ToolBridge ile gelir | Tarayıcı yeterli | Paketin kendisi kurulmalı |
| PDF'i Excel tablosuna çevirme | Var | Birçoğunda var | Pakete göre değişir |
| Farklı türde dosyaları tek listede çevirme | Var | Hizmete ve plana göre değişir | Çoğunda ayrı adım ister |
| Yazdırma ve şirket içi gönderme | Aynı uygulamada | Yok | Yalnız yazdırma |
| Belge düzenleme | **Yok** | Bazılarında var | Var |
| Makro, canlandırma, değişiklik geçmişi | **Taşınmaz** | Hizmete göre değişir | Kendi biçimlerinde korunur |

> Karşılaştırma ürün türlerinin genel özelliklerine göredir; tek tek ürünler değişebilir. ProConvert bir ofis paketinin yerine geçmez: işi belgeyi düzenlemek değil, dönüştürmek ve yazdırmaktır. Karmaşık belgelerde ve PDF'den geri çevirmede sayfa düzeni değişebilir; önemli belgelerde sonucu kontrol edin.

## Nasıl çalışır?

```mermaid
flowchart LR
    K([Kullanıcı]) --> T[ToolBridge.exe]
    T --> Y[Yazdır]
    T --> D[Dönüştür / Birleştir]
    T --> F[Transfer]
    Y --> E[Yerel dönüştürme motoru<br/>ProConvert · PDFium · Pillow]
    D --> E
    E --> Q[(Windows yazıcısı veya ağ yazıcısı)]
    E --> C[(Çıktı klasörü)]
    F <-->|UDP 47892 · TCP 47893| P[Ağdaki diğer ToolBridge]
```

## Şirketinize nasıl uyarlanır?

![Dört adımda kurulum](docs/gorseller/kurulum-adimlari.svg)

Kod değişikliği gerekmez. Kurulum dosyasının yanına kurumunuzun bilgilerini içeren bir [`kurum.json`](kurum.ornek.json) konur; ana sayfa ve destek ekranı buna göre açılır. Tek bilgisayara kurulabilir veya GPO, Intune ve SCCM ile toplu dağıtılabilir.

```mermaid
flowchart TD
    A[Kurulum.exe + kurum.json<br/>aynı klasörde] --> B{Paket SHA-256<br/>doğrulaması}
    B -->|geçti| C[Program kullanıcının<br/>profiline kurulur]
    B -->|geçmedi| X[Kurulum durur]
    C --> D[kurum.json uygulamaya kopyalanır]
    D --> E[İlk açılış]
    E --> F{printers.json<br/>var mı?}
    F -->|evet| G[Hazır yazıcı listesi]
    F -->|hayır| H[Windows yazıcıları<br/>otomatik eklenir]
```

BT ekipleri için ayrıntılar: **[docs/KURULUM.md](docs/KURULUM.md)**

## Gereksinimler

- Windows 10 veya 11, 64 bit
- Kurulum için yaklaşık 1 GB boş alan
- .NET, Office veya Python kurmak **gerekmez**; pakette gelir
- Yazdırmak için Windows'a kurulu bir yazıcı veya IPP destekleyen bir ağ yazıcısının IP adresi

## Güvenlik ve gizlilik

- Belgeler bilgisayardan yalnızca kullanıcı **Transfer** ile gönderdiğinde veya bir ağ yazıcısına yazdırdığında çıkar. Sürücüsüz yazdırmada belge, kullanıcı adı ve dosya adı yazıcıya şifrelenmeden (IPP, TCP 631) gider.
- Transfer yalnızca özel IP aralıklarından bağlantı kabul eder. Gelen dosya kullanıcı onayı olmadan kaydedilmez, riskli türlerde uyarı gösterilir.
- Transfer için gönderen ve alıcının ToolBridge'i açık ve çevrimiçi olmalıdır. Süre ağ hızına göre değişir.
- Transfer trafiği şifrelenmez ve gönderen kimliği doğrulanmaz; güvenilen şirket ağında kullanılmalıdır.

## Demo ve kurulum talebi

**[Talep formunu açın](../../issues/new?template=talep.yml)** ve ihtiyacınızı yazın.

> Talep formu **herkese açıktır**. Telefon, e-posta, IP adresi veya şirket içi bilgi yazmayın.

## Lisans

© 2026 ToolBridge. Tüm hakları saklıdır. Bu repodaki metin ve görseller izinsiz kullanılamaz. Uygulama yalnızca yazılı izinle kurulabilir ve dağıtılabilir.
