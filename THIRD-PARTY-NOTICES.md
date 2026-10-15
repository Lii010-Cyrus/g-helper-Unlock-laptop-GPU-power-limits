# 第三方來源與授權狀態

## G-Helper

- 上游：https://github.com/seerge/g-helper
- 基準提交：`4ba1a0abf4dfd251b65c0cbda23497df78756bbb`（0.285 系列）。
- 授權：GNU GPL version 3；完整原文保留於根目錄 `LICENSE`，原始檔的著作權聲明亦保留。
- 本分支新增 GPU 超功耗頁面、硬體範圍表、設定管理、啟動恢復、正體中文狀態與分享診斷。這不是官方版本，未獲上游背書。


## 上游既有 NuGet 相依套件

本分支沿用 G-Helper 的相依套件，沒有為 GPU 功耗新增 NuGet 套件。

| 套件 | 版本 | 授權／來源 |
| --- | --- | --- |
| FftSharp | 2.2.0 | MIT；https://github.com/swharden/FftSharp |
| NAudio.Wasapi（及 NAudio.Core） | 2.3.0 | MIT；https://github.com/naudio/NAudio |
| NvAPIWrapper.Net | 0.8.1.101 | GNU LGPL version 3；https://github.com/falahati/NvAPIWrapper/blob/master/LICENSE |
| System.Management | 10.0.10 | MIT；https://github.com/dotnet/runtime |
| TaskScheduler | 2.12.2 | MIT；https://github.com/dahall/TaskScheduler |
| WinForms.DataVisualization | 1.10.2 | MIT；https://github.com/kirsan31/WinForms.DataVisualization |

上游內含的 PawnIO 模組與硬體存取程式維持原有來源與使用條件；GPU 功耗頁面本身不安裝 PawnIO 或舊版 Nvpwr 核心驅動。正式散布前須一併保留各相依套件的必要授權與來源資訊，不能只保留這份摘要。

## 未隨本分享包散布

- NVFlash 與其他 ROM 匯出工具：沒有打包；可由使用者自行合法取得並匯出本機 ROM。
- Nvpwr.sys、測試憑證、簽章繞過工具、NVVoltelle：沒有打包或安裝。
- FurMark、PUBG、《永劫無間》：未隨包散布。實測擷圖不代表相關廠商認證或背書。
- 個人 ROM、快取、登錄備份、完整系統日誌、硬體識別資訊及私人 G-Helper 設定：不隨包散布。
