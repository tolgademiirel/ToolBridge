<p align="center"><img src="docs/gorseller/ana-sayfa.png" alt="ToolBridge home screen: print, transfer, convert and merge PDF" width="860"></p>

[Türkçe](README.md) · **English**

# ToolBridge: office printing, document conversion and file transfer

A desktop app for Windows. It **prints, converts, merges and sends** Word, Excel, PowerPoint, PDF and image files over your local network. Documents are not uploaded to the cloud. Company name and support details can be set for each company.

**[Product page](https://tolgademiirel.github.io/ToolBridge/en/)** · **[Request a demo](#request-a-demo)** · **[Installation guide](docs/INSTALL.md)**

> This repository is a product showcase. It does not contain the source code or the first installer. The `.paket` files under Releases are encrypted and only serve the update button (**Güncelle**) of an installed ToolBridge.

> The app's interface is currently in **Turkish**, as shown in the screenshots.

## Why ToolBridge?

| Advantage | What you gain |
|---|---|
| **One app** | No need for separate programs to print, convert, merge PDFs and send files. |
| **No brand software or drivers** | Add a network printer by name and IP address, then print. Windows printers are on the same screen too. |
| **Works without Office** | Prints and converts Word, Excel and PowerPoint files without Microsoft Office installed. |
| **Documents stay in the company** | Conversion runs on the computer itself. You don't need to upload documents to online converters. |
| **Works offline** | Printing and conversion need no internet. Transfer only needs your company network. |
| **Not held back by email limits** | Up to 50 MB per transfer, delivered in about 5 seconds on a fast company network. |
| **No service in between** | Files go straight to the recipient's computer, without passing through a mail server or the cloud. |
| **Batch processing** | Prints or converts many files of different types in one go. |
| **Text from scans** | Recognizes text in images, so there is less to retype. Set up for Turkish text. |
| **Fits your company** | Company name and support details come from a single file, ready for mass deployment. |

## One app for all printers

Employees don't have to install a separate program for each printer brand. If a printer is not set up in Windows, its name and IP address are enough; ToolBridge sends the document straight to the printer without a driver. Printers set up in Windows appear in the same list, whatever the brand.

```mermaid
flowchart LR
    U([Employee]) --> T[ToolBridge]
    T -->|printer in Windows| W[Windows driver]
    T -->|name and IP only| D[Direct over network, no driver]
    W --> A[Brand A printer]
    W --> B[Brand B printer]
    D --> C[Brand C printer]
```

> Driverless printing needs a network printer that supports IPP. Printers that require a user code, or are connected by USB, must be installed in Windows. Options such as color and duplex depend on the printer.

## What does it do?

| | Feature | Details |
|---|---|---|
| 🖨️ | **Print** | Word, Excel, PowerPoint, PDF and images. Color, duplex, copies, paper, orientation, scaling and page range |
| 🔁 | **Convert** | ProConvert engine: between 14 document and 12 image formats, with text recognition (OCR) for images |
| 📎 | **Merge PDF** | Combines several PDFs into one file in the order you choose |
| 📤 | **Transfer** | To other ToolBridge users on the same network, up to 50 MB at a time |
| 🕘 | **History** | Search and filter past operations |

| Print | Convert |
|---|---|
| ![Print screen](docs/gorseller/yazdir.png) | ![Convert screen](docs/gorseller/donustur.png) |
| **Transfer** | **Support (from kurum.json)** |
| ![Transfer screen](docs/gorseller/transfer.png) | ![Support screen](docs/gorseller/destek.png) |

## ProConvert: ToolBridge's own conversion engine

Conversion is done by **ProConvert**, an engine developed for ToolBridge. It reads the document, lays out the pages and writes the target file itself, without running another office program in the background.

| Function | What it does |
|---|---|
| **Documents** | Between DOC, DOCX, ODT, RTF, TXT and HTML, with text formatting, tables and images |
| **Spreadsheets** | Between XLS, XLSX, ODS and CSV, with formulas, borders, merged cells and number formats |
| **Presentations** | Between PPT, PPTX and ODP |
| **To PDF** | All Office formats, HTML and images, with headers, footers and page layout |
| **From PDF** | Editable text and tables in Word, tables split into cells in Excel, editable boxes in PowerPoint |
| **Across types** | Excel to Word, Word to PowerPoint, slides to documents |
| **Images** | Between JPG, PNG, BMP, GIF, TIFF, ICO, WEBP, SVG, AVIF and TGA, plus an image of a document's first page |
| **Text recognition** | Reads text in scanned PDFs and images with the OCR built into Windows |

### How it differs from other solutions

| | ProConvert (ToolBridge) | Online converters | Desktop office suites |
|---|---|---|---|
| Where is the file processed? | On your computer | On the service's servers | On your computer |
| Internet needed? | No | Yes | Usually not for conversion |
| Extra software needed? | No, included in ToolBridge | Just a browser | The suite itself |
| PDF to Excel tables | Yes | Many offer it | Depends on the suite |
| Different file types in one list | Yes | Depends on service and plan | Usually separate steps |
| Printing and LAN file transfer | In the same app | No | Printing only |
| Document editing | **No** | Some offer it | Yes |
| Macros, animations, change history | **Not carried over** | Depends on the service | Kept in their own formats |

> This compares general product types; individual products may differ. ProConvert does not replace an office suite: it converts and prints documents, it does not edit them. Page layout can change with complex documents and when converting from PDF, so check the result for important files.

## How does it work?

```mermaid
flowchart LR
    K([User]) --> T[ToolBridge.exe]
    T --> Y[Print]
    T --> D[Convert / Merge]
    T --> F[Transfer]
    Y --> E[Local conversion engine<br/>ProConvert · PDFium · Pillow]
    D --> E
    E --> Q[(Windows printer or network printer)]
    E --> C[(Output folder)]
    F <-->|UDP 47892 · TCP 47893| P[Other ToolBridge users on the LAN]
```

## How is it adapted to your company?

![Setup in four steps](docs/gorseller/setup-steps.svg)

No code changes are needed. Place a [`kurum.json`](kurum.ornek.json) file with your company details next to the installer, and the home and support screens will use them. Install on one computer or deploy with GPO, Intune or SCCM.

Details for IT teams: **[docs/INSTALL.md](docs/INSTALL.md)**

## Requirements

- Windows 10 or 11, 64-bit
- About 1 GB of free space for installation
- **No need** to install .NET, Office or Python; everything is included
- For printing: a printer installed in Windows, or the IP address of a network printer that supports IPP

## Security and privacy

- Documents leave the computer only when the user sends them with **Transfer** or prints to a network printer. In driverless printing, the document, the user name and the file name go to the printer unencrypted (IPP, TCP 631).
- Transfer accepts connections only from private IP ranges. Incoming files are not saved without the user's approval, and risky file types trigger a warning.
- ToolBridge must be open and online on both computers. Speed depends on your network.
- Transfers are not encrypted and the sender's identity is not verified. Use it on a trusted company network.

## Request a demo

**[Open the request form](../../issues/new?template=request.yml)** and tell us what you need.

> The request form is **public**. Do not include phone numbers, email addresses, IP addresses or internal company information.

## License

© 2026 ToolBridge. All rights reserved. The text and images in this repository may not be used without permission. The app may be installed and distributed only with written permission.
