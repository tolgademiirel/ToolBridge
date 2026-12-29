# Company installation guide

[Türkçe](KURULUM.md) · **English**

For IT teams. Names, addresses and IPs in the examples are made up; replace them with your own. Menu names are given in Turkish as they appear in the app, with the English meaning in brackets.

> The installer (`ToolBridge-1.9-Kurulum.exe`) is not public. It is provided [on request](../README.en.md#request-a-demo).

## 1. Company details: `kurum.json`

Copy [kurum.ornek.json](../kurum.ornek.json) as `kurum.json`, edit it and save it as **UTF-8**. Keep the field names as they are.

| Field | Meaning | Where it appears |
|---|---|---|
| `KurumAdi` | Company name | "Developed for …" line on the home screen (in Turkish) |
| `DestekEposta` | Support email | Support screen, and as the recipient of the email draft |
| `DestekTelefon` | Support phone | Support screen |
| `DestekDahili` | Extension | Support screen |
| `Gelistirici` | Developer name | "Geliştirici" (Developer) row under Settings › About |

All fields are optional. Empty ones are not shown. If `DestekEposta` is empty, the draft opens without a recipient.

You can provide the file in two ways:

- **With the installer:** put it in the same folder as `ToolBridge-1.9-Kurulum.exe`; setup copies it.
- **After installation:** put it at `%LOCALAPPDATA%\Programs\ToolBridge\1.9\kurum.json` and restart the app.

## 2. Printers

The printer **does not have to be installed in Windows**. There are two ways:

- **Windows printer:** pick it from the list; it prints through its Windows driver.
- **Name and IP only:** enter the printer's name and IP address in Ayarlar [Settings] and save. ToolBridge checks the connection and sends documents straight to the printer, without a driver.

Driverless printing needs a printer that accepts **IPP** over the network (TCP 631), which most current office printers do. Printers that require a user code or password, or are connected by USB only, must be installed in Windows.

**Automatic (recommended):** do nothing. On first launch, the computer's Windows printers are added to the list.

**Ready-made list:** if everyone should see the same names, edit [printers.ornek.json](../printers.ornek.json) and copy it here **before the user opens the app for the first time**:

```
%APPDATA%\ToolBridge\printers.json
```

| Field | Description |
|---|---|
| `Name` | Name shown to the user |
| `QueueName` | Printer name in Windows. For a shared printer use `\\server\printer`; in JSON, write every `\` twice |
| `IpAddress` | If the queue name is empty or not found, a Windows printer using this IP is looked up first; if there is none, the document is sent directly to this IP |
| `IsDefault` | Should be `true` for one printer only |

To see the printer names in Windows:

```powershell
Get-Printer | Select-Object Name, PortName
```

> Overwriting this file for existing users removes the printers they added themselves.

## 3. Firewall (Transfer only)

```mermaid
sequenceDiagram
    participant A as Computer A
    participant B as Computer B
    A-->>B: UDP 47892 broadcast: "I'm online" (every 3 s)
    B-->>A: UDP 47892 broadcast
    A->>B: TCP 47893: send file
    B->>B: User accepts or declines
```

In an administrator PowerShell on each computer (or through GPO):

```powershell
New-NetFirewallRule -DisplayName "ToolBridge Discovery" -Direction Inbound -Protocol UDP -LocalPort 47892 -RemoteAddress LocalSubnet -Profile Domain,Private -Action Allow
```

```powershell
New-NetFirewallRule -DisplayName "ToolBridge Transfer" -Direction Inbound -Protocol TCP -LocalPort 47893 -RemoteAddress LocalSubnet -Profile Domain,Private -Action Allow
```

Discovery uses broadcast, which normally does not cross VLANs. Users see each other on the **same subnet**. If you will not use Transfer, leave these ports closed; other features are not affected.

## 4. Installation

### Single computer

Double-click `ToolBridge-1.9-Kurulum.exe`. Setup does not require administrator rights and installs for that user only. If the Turkish Windows OCR language is missing, setup may ask for administrator approval to download it. If declined, only text recognition is unavailable.

### Mass deployment

The app is installed in the **user profile**, so the command must run as the **signed-in user**, not as SYSTEM.

| Method | Setting |
|---|---|
| **GPO** | User Configuration › Windows Settings › Scripts › Logon |
| **Intune (Win32)** | Install behavior: **User** |
| **SCCM / MECM** | Install for user, only when a user is logged on |

Put the three files on a share and use this script. Change the share path, and give users **read-only** access to the share.

```powershell
$source = '\\server\deploy\ToolBridge'
$target  = "$env:LOCALAPPDATA\Programs\ToolBridge\1.9\ToolBridge.exe"
$config   = "$env:APPDATA\ToolBridge"
$setup   = "$source\ToolBridge-1.9-Kurulum.exe"

# Installs when the app is missing or the installer on the share is newer.
if (-not (Test-Path $target) -or (Get-Item $target).LastWriteTime -lt (Get-Item $setup).LastWriteTime) {
    # The printer list is copied only on first install, so it never overwrites the user's own list.
    if ((Test-Path "$source\printers.json") -and -not (Test-Path "$config\printers.json")) {
        New-Item -ItemType Directory -Force $config | Out-Null
        Copy-Item "$source\printers.json" $config
    }
    $p = Start-Process $setup -ArgumentList '/S' -Wait -PassThru
    exit $p.ExitCode
}
```

- **Success code:** `0`. Verification or file errors return `2`.
- Silent setup (`/S`) shows no windows. If ToolBridge is open, setup does not close it but waits up to 10 hours for the user to do so. A second setup started meanwhile exits at once with code `2`. It does not install a missing OCR language.
- **Intune detection rule:** the file `%LOCALAPPDATA%\Programs\ToolBridge\1.9\ToolBridge.exe` exists. When you deploy an update, use "date modified is later than the new package" for the same file instead; "file exists" also counts an old build as up to date.
- The installer is not digitally signed. If you use SmartScreen or application control (AppLocker, WDAC), sign it with your own certificate or add an allow rule.

## 5. Checklist

- [ ] The company name appears on the home screen
- [ ] The Destek [Support] screen shows the right email and phone
- [ ] Printers are listed under Yazdır › Cihazlar [Print › Devices]
- [ ] A test page prints correctly in portrait and landscape
- [ ] A Word document converts to PDF
- [ ] Right-clicking a PDF in File Explorer shows **ToolBridge ile Toplu Yazdır** [Batch print with ToolBridge] (on Windows 11 under **Show more options**)
- [ ] Two computers see each other under Çevrimiçi kişiler [Online people]

## 6. Updating and uninstalling

**Automatic update (1.9.2 and later):** a few seconds after every start, and once an hour while it stays open, ToolBridge checks the GitHub release page (1.9.10 and earlier check less often). If there is a new version, an update button (**Güncelle**) appears above the version number at the bottom left. The package is not downloaded until the user clicks it, and it is not installed without confirmation. Packages with an invalid signature are rejected. Without internet the app works as usual.

- The computer needs HTTPS (TCP 443) access to `github.com` and `*.githubusercontent.com`. If these are blocked, the button does not appear; update manually as described below.
- No user, computer or document information is sent to GitHub. As with any web request, GitHub sees the company's public IP address.

**Manual update:** close ToolBridge and run the new installer. The new version is verified first, then the old program files are removed completely. Settings, printers and `kurum.json` are kept. A new `kurum.json` placed next to the installer replaces the old one.

**Uninstall:** close ToolBridge first. Then use Windows Settings › Apps › ToolBridge 1.9, or silently:

```powershell
& "$env:LOCALAPPDATA\Programs\ToolBridge\1.9\Kaldir.exe" /S
```

User settings and history remain in `%APPDATA%\ToolBridge` and can be deleted manually.

## 7. Where are the files?

| Location | Contents |
|---|---|
| `%LOCALAPPDATA%\Programs\ToolBridge\1.9` | Program and `kurum.json` |
| `%APPDATA%\ToolBridge` | Printers, preferences, history |
| `%APPDATA%\ToolBridge\logs` | Logs. They **contain user, computer and file names**; check them before sharing |

## 8. Troubleshooting

| Symptom | Solution |
|---|---|
| Company details are missing | Is the file named `kurum.json` (not `kurum.json.txt`)? Is the JSON valid? Restart the app and check the `logs` folder |
| "Windows yazıcı kuyruğu bulunamadı" [print queue not found] | `QueueName` must match the name in the `Get-Printer` output exactly, or the printer's IP address must be entered |
| "Yazıcıya ulaşılamadı" [printer unreachable] | Is the IP address right, is the printer on, is TCP 631 open? |
| "Sürücüsüz yazdırmayı desteklemiyor" [driverless printing not supported] | Turn on IPP in the printer's settings or install the printer in Windows |
| The app opens slowly | Security software scans new program files the first time they run. Setup triggers that scan itself without showing a window. If it stays slow, check the time in the "Pencere açıldı" [window opened] line in the `logs` folder |
| Duplex is rejected | Enable the duplex unit in the printer properties |
| A spreadsheet prints too small | Change the orientation or choose "Tüm Sütunları Bir Sayfaya Sığdır" [Fit all columns on one page] |
| Slides look small on the page | Set the orientation to "Yatay" [Landscape] |
| Other users are not visible | Are they on the same subnet, is the app open on both sides, is UDP 47892 open? |
| Files are not delivered | Are receiving and the download folder set up on the recipient's side, is TCP 47893 open? |
| Text recognition does not work | Windows Settings › Language › Turkish › Optical character recognition |
| Setup could not be verified | Close the app, make sure 1 GB is free, and request the file again |
