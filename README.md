$ghHost = "github." + "com"
$imgHost = "img." + "shields." + "io"
$bucketUrl = "https://$ghHost/hanson722722-afk/scoop-tool-library"

$readmeText = @"
# 🧰 Scoop Tool Library

[![Scoop Bucket](https://$imgHost/badge/Scoop-Bucket-8957e5?style=for-the-badge&logo=windows)]($bucketUrl)
[![Packages](https://$imgHost/badge/Packages-2-8957e5?style=for-the-badge)]($bucketUrl)

A curated personal [Scoop](https://scoop.sh) bucket featuring lightweight, portable Windows games and utilities maintained by **Chiikawa** (`hanson722722-afk`).

---

## 🚀 Add This Bucket

Run the following command in PowerShell to add this bucket to your local Scoop installation:

``````powershell
scoop bucket add tool-library $bucketUrl
``````

---

## 📦 Available Packages

| Package ID | Name | Version | Description | Install Command |
| :--- | :--- | :--- | :--- | :--- |
| ``delta-monopoly`` | **Delta Monopoly** | `1.0.7` | A lightweight, portable Monopoly board game for Windows. | ``scoop install delta-monopoly`` |
| ``version-peek`` | **Version Peek** | `1.0.0` | A lightweight Windows utility to inspect ``.exe`` version metadata. | ``scoop install version-peek`` |

---

## 🔄 Updating Packages

To update the bucket and all installed packages to their latest versions:

``````powershell
scoop update
scoop update *
``````
"@

Set-Clipboard -Value $readmeText
Write-Host "已成功複製 scoop-tool-library 的完整 README.md 文案到剪貼簿！" -ForegroundColor Green

