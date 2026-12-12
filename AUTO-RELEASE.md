# 自動發布與套件管理規劃

本文整理 Facebook Messenger App 的發布自動化，以及 HeresyApps 的 Homebrew Tap 與 Scoop Bucket。

## 目前的 HeresyApps 套件來源

[KHeresy/HeresyApps](https://github.com/KHeresy/HeresyApps) 是集中管理 Heresy 軟體發布與套件描述的 repository。目前提供 Homebrew Tap；Scoop manifest 會在下一個含 ZIP 的正式 Release 後自動建立。

```text
HeresyApps/
├── Casks/
│   └── facebook-messenger-app.rb
├── bucket/
│   └── facebook-messenger-app.json
└── README.md
```

Cask 描述 macOS App 的版本、下載網址、SHA256 與安裝後處理。現在提供 Apple Silicon（arm64）DMG；安裝或升級後會執行 `xattr` 清除 Gatekeeper quarantine。

使用者安裝指令：

```bash
brew tap KHeresy/apps https://github.com/KHeresy/HeresyApps
brew install --cask KHeresy/apps/facebook-messenger-app
```

升級指令：

```bash
brew update
brew upgrade --cask facebook-messenger-app
```

日後可在 `Casks/` 中為其他 macOS App 增加各自的 Cask 檔案；其他平台的套件描述可放在對應的目錄，例如 Scoop 的 `bucket/`。

## Release 後更新 Homebrew Cask

來源專案的 `.github/workflows/update-homebrew-cask.yml` 監聽 GitHub Release 的 `published` 事件。正式發布非預發行版 Release 後，workflow 會：

1. 讀取該次 Release 的 tag，而不是查詢可能不同步的「最新 Release」。
2. 驗證 tag 格式 `v版本+YYYYMMDD`，例如 `v1.6.0+20261201`。
3. 下載該 Release 的 arm64 DMG 與 Windows ZIP，計算 SHA256。
4. 將 HeresyApps 的 Homebrew Cask 版本與 SHA256，以及 Scoop manifest 的版本、ZIP URL 與 SHA256 一起更新，驗證格式後提交並推送至 `main`。

### GitHub token 與分支權限

跨 repository 推送需要在 `KHeresy/FacebookMessengerApp` 設定 Actions secret `HERESYAPPS_TOKEN`。建議使用 fine-grained personal access token，Resource owner 設為 `KHeresy`、只選取 `HeresyApps`，並授予 **Contents: Read and write**。必要的 Metadata read-only 權限保持預設即可。

HeresyApps 的 `main` 必須允許該 token 直接推送。若分支保護規則禁止直接 push，需將 workflow 改為建立 Pull Request。Workflow 應先合併到來源 repository 的預設分支，GitHub 才會依它處理之後的 Release 事件。

目前的 Release 流程先建立 draft；只有 draft 被正式發布後，`published` 事件才會觸發套件描述更新。既有 Release 尚未包含 Scoop ZIP，因此 Scoop manifest 會在下一個含 ZIP 的正式 Release 發布後建立；新加 workflow 不會自動補跑過去已發布的 Release。

## Windows 套件管理方案評估

UniGetUI 是多種套件管理器的圖形介面，不是獨立的套件來源。它支援 WinGet、Scoop 與 Chocolatey 等來源；使用者在 UniGetUI 中能搜尋及更新哪些套件，取決於相應套件管理器與來源的設定。

| 方案 | Heresy 控制更新的方式 | 使用者首次設定 | 主要考量 |
| --- | --- | --- | --- |
| Scoop 自訂 Bucket | 在 HeresyApps 的 Git repository 維護 JSON manifest，Release Action 可直接更新 | 安裝 Scoop 並加入 HeresyApps Bucket | 最接近目前 Tap 的集中管理方式；使用 ZIP 由 Scoop 管理檔案與版本 |
| Chocolatey Community Repository | 建立並發布 Chocolatey `.nupkg` 套件 | 使用 Chocolatey Community Repository | 社群來源有驗證／審查流程；不能只把套件檔提交到一般 Git repo 當成套件來源 |
| WinGet Community Repository | 維護 WinGet YAML manifests，發布時可自動建立或更新提交 PR | 套件上架後通常可直接使用 WinGet source | 要經過 manifest 驗證與 repository 審查；合併時間不完全由 Heresy 控制 |

### Scoop 自訂 Bucket

Scoop Bucket 已納入發布流程，並沿用 HeresyApps repository：

```text
HeresyApps/
├── Casks/
│   └── facebook-messenger-app.rb
├── bucket/
│   └── facebook-messenger-app.json
└── README.md
```

使用者可加入 Bucket 後透過 Scoop 或 UniGetUI 管理安裝與更新：

```powershell
scoop bucket add heresyapps https://github.com/KHeresy/HeresyApps
scoop install heresyapps/facebook-messenger-app
```

Windows 建置會保留 NSIS `.exe` 給一般下載者，並額外產生解壓即可用的 ZIP 給 Scoop。Release 正式發布後，同一個 workflow 會下載 DMG 與 ZIP、計算 SHA256，並將 Homebrew Cask 與 `bucket/facebook-messenger-app.json` 一起提交。Scoop manifest 版本使用 `主版本.日期`（例如 `1.6.0.20261206`），下載網址則使用原始 Release tag（例如 `v1.6.0+20261206`）。

### Windows 實作前需驗證

目前 Windows 同時產生 NSIS 安裝程式與 Scoop ZIP。Scoop ZIP 直接解壓至版本目錄並建立開始功能表捷徑，不執行 NSIS 安裝器。仍需在乾淨 Windows 環境實測：

- ZIP 解壓後主程式與捷徑路徑正確，且升級時應用程式資料仍保留。
- 從既有手動安裝版本轉換為套件管理器安裝時的行為。
- UniGetUI 是否能透過已加入的 Scoop Bucket 正確列出套件及提供更新。

目前已發布的 Release 尚未包含 Scoop ZIP；新設定不會補跑既有 Release，因此 Bucket manifest 會在下一個含 ZIP 的正式 Release 發布後建立。第一次公開使用 Scoop 前，需確認乾淨 Windows 上可安裝、更新日期版及解除安裝，並驗證 Scoop 能辨識日期版版本順序。

### 何時考慮 Chocolatey 或 WinGet

- 若希望使用者不用額外加入自訂 Bucket、並優先使用公開套件目錄，可評估 WinGet；需接受提交 PR、驗證及審查流程。
- 若使用者群體已廣泛使用 Chocolatey，且願意遵守其套件格式與社群來源審查流程，可另外維護 Chocolatey 套件。若要完全控制發布，需選擇可供 Chocolatey 使用的套件 feed；一般 Git repository 本身不等同於 NuGet feed。
- 這些方式並不互斥。可先提供 Scoop Bucket，再視使用者需求增加 WinGet 或 Chocolatey 發布。

## 參考資料

- [HeresyApps Homebrew Tap](https://github.com/KHeresy/HeresyApps)
- [Scoop Buckets](https://github.com/ScoopInstaller/Scoop/wiki/Buckets)
- [Scoop App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)
- [UniGetUI](https://github.com/Devolutions/UniGetUI)
- [Microsoft：Submit packages to WinGet](https://learn.microsoft.com/windows/package-manager/package/repository)
- [Chocolatey：Creating Packages](https://docs.chocolatey.org/en-us/create/create-packages/)
- [Chocolatey：Hosting Packages](https://docs.chocolatey.org/en-us/features/host-packages/)
- [Chocolatey：Community Repository Moderation](https://docs.chocolatey.org/en-us/community-repository/moderation/)
