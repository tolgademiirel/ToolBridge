# Şirkete özel kurulum kılavuzu

**Türkçe** · [English](INSTALL.md)

BT ekipleri için. Örneklerdeki ad, adres ve IP'ler uydurmadır; kendi değerlerinizle değiştirin.

> Kurulum paketi (`ToolBridge-1.9-Kurulum.exe`) herkese açık değildir; [talep üzerine](../README.md#demo-ve-kurulum-talebi) verilir.

## 1. Kurum bilgileri: `kurum.json`

[kurum.ornek.json](../kurum.ornek.json) dosyasını `kurum.json` adıyla kopyalayıp düzenleyin ve **UTF-8** olarak kaydedin.

| Alan | Nerede görünür? |
|---|---|
| `KurumAdi` | Ana sayfada "… için geliştirilmiştir." satırı |
| `DestekEposta` | Destek ekranı; hazırlanan e-posta taslağının alıcısı |
| `DestekTelefon` | Destek ekranı |
| `DestekDahili` | Destek ekranında "Dahili …" |
| `Gelistirici` | Ayarlar › Hakkında bölümünde "Geliştirici" satırı |

Bütün alanlar isteğe bağlıdır. Boş bırakılan satır ekranda görünmez. `DestekEposta` boşsa taslak alıcısız açılır.

Dosyayı iki yoldan verebilirsiniz:

- **Kurulumla birlikte:** `ToolBridge-1.9-Kurulum.exe` ile aynı klasöre koyun; kurulum kopyalar.
- **Kurulumdan sonra:** `%LOCALAPPDATA%\Programs\ToolBridge\1.9\kurum.json` konumuna koyup uygulamayı yeniden açın.

## 2. Yazıcılar

Yazıcının Windows'a kurulu olması **şart değildir**. İki yol vardır:

- **Windows'taki yazıcı:** Listeden seçilir, Windows sürücüsüyle basılır.
- **Yalnızca ad ve IP:** Ayarlar'da yazıcının adını ve IP adresini yazıp kaydedin. ToolBridge bağlantıyı denetler ve belgeyi sürücü olmadan, doğrudan yazıcıya gönderir.

Sürücüsüz yazdırma için yazıcının ağdan **IPP** (TCP 631) kabul etmesi gerekir; güncel ofis yazıcılarının çoğunda bulunur. Yazıcı kullanıcı kodu veya parola istiyorsa ya da yalnızca USB ile bağlıysa Windows'a kurulmalıdır.

**Otomatik (önerilen):** Hiçbir şey yapmayın. İlk açılışta bilgisayardaki Windows yazıcıları listeye eklenir.

**Hazır liste:** Herkeste aynı adlar görünsün istiyorsanız [printers.ornek.json](../printers.ornek.json) dosyasını düzenleyip kullanıcı uygulamayı **ilk kez açmadan önce** şuraya kopyalayın:

```
%APPDATA%\ToolBridge\printers.json
```

| Alan | Açıklama |
|---|---|
| `Name` | Kullanıcının gördüğü ad |
| `QueueName` | Windows'taki yazıcı adı. Paylaşılan yazıcıda `\\sunucu\yazici`; JSON içinde her `\` iki kez yazılır |
| `IpAddress` | Kuyruk adı boşsa veya bulunamazsa, önce bu IP'yi kullanan Windows yazıcısı aranır; o da yoksa belge doğrudan bu IP'ye gönderilir |
| `IsDefault` | Yalnızca bir yazıcıda `true` olmalı |

Windows'taki yazıcı adlarını görmek için:

```powershell
Get-Printer | Select-Object Name, PortName
```

> Bu dosyayı mevcut kullanıcıların üzerine yazarsanız kendi eklediği yazıcılar silinir.

## 3. Güvenlik duvarı (yalnızca Transfer için)

```mermaid
sequenceDiagram
    participant A as Bilgisayar A
    participant B as Bilgisayar B
    A-->>B: UDP 47892 yayın: "çevrimiçiyim" (3 sn'de bir)
    B-->>A: UDP 47892 yayın
    A->>B: TCP 47893: dosya gönder
    B->>B: Kullanıcı kabul eder veya reddeder
```

Yönetici PowerShell'inde, her bilgisayarda (veya GPO ile):

```powershell
New-NetFirewallRule -DisplayName "ToolBridge Kesif" -Direction Inbound -Protocol UDP -LocalPort 47892 -RemoteAddress LocalSubnet -Profile Domain,Private -Action Allow
```

```powershell
New-NetFirewallRule -DisplayName "ToolBridge Transfer" -Direction Inbound -Protocol TCP -LocalPort 47893 -RemoteAddress LocalSubnet -Profile Domain,Private -Action Allow
```

Keşif, yayın (broadcast) ile çalışır; yayınlar normalde VLAN'lar arasında geçmez. Kullanıcılar birbirini **aynı alt ağda** görür. Transferi kullanmayacaksanız bu portları açmayın; diğer özellikler etkilenmez.

## 4. Kurulum

### Tek bilgisayar

`ToolBridge-1.9-Kurulum.exe` dosyasına çift tıklayın. Kurulum yönetici hakkı istemez ve yalnızca o kullanıcı için yapılır. Türkçe Windows OCR dili eksikse kurulum onu indirmek için yönetici onayı isteyebilir; reddedilirse yalnızca metin tanıma çalışmaz.

### Toplu dağıtım

Uygulama **kullanıcı profiline** kurulduğu için komut SYSTEM hesabıyla değil, **oturum açan kullanıcı** bağlamında çalışmalıdır.

| Yöntem | Ayar |
|---|---|
| **GPO** | Kullanıcı Yapılandırması › Windows Ayarları › Betikler › Oturum Açma |
| **Intune (Win32)** | Install behavior: **User** |
| **SCCM / MECM** | Kullanıcı için yükle, yalnızca kullanıcı oturumdayken |

Üç dosyayı bir paylaşıma koyun ve şu betiği kullanın. Paylaşım yolunu değiştirin; paylaşımda kullanıcılara yalnızca **okuma** izni verin.

```powershell
$kaynak = '\\sunucu\dagitim\ToolBridge'
$hedef  = "$env:LOCALAPPDATA\Programs\ToolBridge\1.9\ToolBridge.exe"
$ayar   = "$env:APPDATA\ToolBridge"
$paket  = "$kaynak\ToolBridge-1.9-Kurulum.exe"

# Program yoksa veya paylaşımdaki kurulum dosyası daha yeniyse kurulur.
if (-not (Test-Path $hedef) -or (Get-Item $hedef).LastWriteTime -lt (Get-Item $paket).LastWriteTime) {
    # Hazır yazıcı listesi yalnızca ilk kurulumda kopyalanır, kullanıcının listesini ezmez.
    if ((Test-Path "$kaynak\printers.json") -and -not (Test-Path "$ayar\printers.json")) {
        New-Item -ItemType Directory -Force $ayar | Out-Null
        Copy-Item "$kaynak\printers.json" $ayar
    }
    $p = Start-Process $paket -ArgumentList '/S' -Wait -PassThru
    exit $p.ExitCode
}
```

- **Başarı kodu:** `0`. Doğrulama veya dosya hatasında `2` döner.
- Sessiz kurulum (`/S`) ekrana hiçbir pencere açmaz. ToolBridge açıksa kapatmaz, kullanıcı kapatana kadar en çok 10 saat bekler. Bu sırada başlatılan ikinci bir kurulum `2` koduyla hemen kapanır. Eksik OCR dilini yüklemez.
- **Intune algılama kuralı:** `%LOCALAPPDATA%\Programs\ToolBridge\1.9\ToolBridge.exe` dosyası var. Güncelleme dağıtırken aynı dosya için "değiştirilme tarihi, yeni paketin tarihinden sonra" kuralını seçin; yalnızca "dosya var" kuralı eski kurulumu da güncel sayar.
- Kurulum dosyası dijital imzalı değildir. SmartScreen veya uygulama denetimi (AppLocker, WDAC) kullanıyorsanız kendi sertifikanızla imzalayın ya da izin kuralı ekleyin.

## 5. Kontrol listesi

- [ ] Ana sayfada kurum adı görünüyor
- [ ] Destek ekranında doğru e-posta ve telefon var
- [ ] Yazdır › Cihazlar listesinde yazıcılar geliyor
- [ ] Deneme sayfası dikey ve yatay doğru basılıyor
- [ ] Bir Word belgesi PDF'e dönüşüyor
- [ ] Dosya Gezgini'nde bir PDF'e sağ tıklayınca **ToolBridge ile Toplu Yazdır** çıkıyor (Windows 11'de **Diğer seçenekleri göster** altında)
- [ ] İki bilgisayar birbirini "Çevrimiçi kişiler" altında görüyor

## 6. Güncelleme ve kaldırma

**Otomatik güncelleme (1.9.2 ve sonrası):** ToolBridge her açılıştan birkaç saniye sonra, açık kaldıkça da saatte bir GitHub'daki sürüm sayfasına bakar (1.9.10 ve öncesi daha seyrek bakar). Yeni sürüm varsa sol alttaki sürüm numarasının üstünde **Güncelle** düğmesi çıkar. Kullanıcı düğmeye basmadan paket inmez, onay vermeden kurulmaz. İmzası tutmayan paket kurulmaz. İnternet yoksa uygulama normal çalışır.

- Bilgisayarın `github.com` ve `*.githubusercontent.com` adreslerine HTTPS (TCP 443) ile erişebilmesi gerekir. Bu adresler kapalıysa düğme çıkmaz; aşağıdaki gibi elle güncelleyin.
- GitHub'a kullanıcı, bilgisayar veya belge bilgisi gönderilmez. Her web isteğinde olduğu gibi şirketin internet adresi GitHub tarafından görülür.

**Elle güncelleme:** ToolBridge'i kapatıp yeni kurulum dosyasını çalıştırın. Yeni sürüm önce doğrulanır, sonra eski program dosyaları bütünüyle kaldırılır. Ayarlar, yazıcılar ve `kurum.json` korunur. Yanına yeni bir `kurum.json` koyarsanız eskisinin yerine geçer.

**Kaldırma:** Önce ToolBridge'i kapatın. Windows Ayarları › Uygulamalar › ToolBridge 1.9 veya sessizce:

```powershell
& "$env:LOCALAPPDATA\Programs\ToolBridge\1.9\Kaldir.exe" /S
```

ToolBridge açıksa sessiz kaldırma hiçbir dosyayı silmeden durur. Kullanıcı ayarları ve geçmiş `%APPDATA%\ToolBridge` klasöründe kalır; istenirse elle silinir.

## 7. Dosyalar nerede?

| Konum | İçerik |
|---|---|
| `%LOCALAPPDATA%\Programs\ToolBridge\1.9` | Program ve `kurum.json` |
| `%APPDATA%\ToolBridge` | Yazıcılar, tercihler, işlem geçmişi |
| `%APPDATA%\ToolBridge\logs` | Günlükler. **Kullanıcı, bilgisayar ve dosya adları içerir**; paylaşmadan önce kontrol edin |

## 8. Sorun giderme

| Belirti | Çözüm |
|---|---|
| Kurum bilgileri görünmüyor | Dosya adı `kurum.json` mu (`kurum.json.txt` değil)? JSON geçerli mi? Uygulamayı yeniden açın, `logs` klasörüne bakın |
| "Windows yazıcı kuyruğu bulunamadı" | `QueueName`, `Get-Printer` çıktısındaki adla birebir aynı olmalı ya da yazıcının IP adresi girilmeli |
| "Yazıcıya ulaşılamadı" | IP adresi doğru mu, yazıcı açık mı, TCP 631 açık mı? |
| "Sürücüsüz yazdırmayı desteklemiyor" | Yazıcı ayarlarında IPP'yi açın veya yazıcıyı Windows'a kurun |
| Açılış uzun sürüyor | Güvenlik yazılımı yeni program dosyalarını ilk açılışta tarar. Kurulum bu taramayı pencere göstermeden kendisi yaptırır. Sürüyorsa `logs` klasöründe "Pencere açıldı" satırındaki süreye bakın |
| Çift taraf reddediliyor | Yazıcı özelliklerinde çift taraf ünitesini etkinleştirin |
| Tablo çok küçük basılıyor | Yönü değiştirin veya "Tüm Sütunları Bir Sayfaya Sığdır" seçin |
| Sunum sayfada küçük kalıyor | Yönü "Yatay" yapın |
| Diğer kullanıcılar görünmüyor | Aynı alt ağda mı, iki tarafta da uygulama açık mı, UDP 47892 açık mı? |
| Dosya gitmiyor | Alıcıda transfer alımı ve indirme klasörü ayarlı mı, TCP 47893 açık mı? |
| Metin tanıma çalışmıyor | Windows Ayarları › Dil › Türkçe › Optik karakter tanıma |
| Kurulum doğrulanamadı | Uygulamayı kapatın, 1 GB boş alan olduğundan emin olun, dosyayı yeniden isteyin |
