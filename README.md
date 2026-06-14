# TRC Picco — Releases

Public release downloads for **TRC Picco**, the Windows warehouse scanning host application.

## Download latest version

https://github.com/trcsolution/inv-picco-releases/releases/latest

## Installation

1. **Register PLServer.ocx** on the machine (one-time, run as Administrator):
   ```regsvr32 "C:\path\to\PLServer.ocx"```  
2. Extract the ZIP to a permanent folder, e.g. `C:\TrcPicco`
3. Edit **`appsettings.json`** — set SAP credentials, API key, and site ID
4. Run **`TrcPicco.exe`**

> .NET 8 runtime is bundled — no separate .NET installation required.
