# 第三方來源與授權狀態

## G-Helper

- 上游：https://github.com/seerge/g-helper
- 基準提交：`4ba1a0abf4dfd251b65c0cbda23497df78756bbb`（0.285 系列）。
- 授權：GNU GPL version 3；完整原文保留於根目錄 `LICENSE`，原始檔的著作權聲明亦保留。
- 本分支新增 GPU 超功耗頁面、硬體範圍表、設定管理、啟動恢復、正體中文狀態與分享診斷。這不是官方版本，未獲上游背書。

## NvpwrControl 功耗後端——公開散布尚未釐清

本機來源為使用者提供的 `NvpwrControl_Blackwell_Universal_v2_5_0_beta_pcf_buildfix8.zip`，SHA-256：

`962AAC17374BC8C551BEFF225665FC020D842E1D0892179761637DAF1B63AD3D`

私人預覽的 `third_party/NvpwrControl` 是該來源的修改副本，改為 CLI 橋接、單一 GPU 辨識、依型號範圍與本機 ROM/OEM 解析，不提供電壓調整介面。原始技術包括 NVIDIA PCF runtime 目標解析、ROM 功耗結構解析及 MAX 覆寫。

在本機套件及相關公開專案中尚未找到明確的再散布授權。**提供原始碼、可以下載、付費取得或加上來源連結，都不等於已授權再散布。** 不能把此後端自動重新授權成 GPL、MIT，或宣稱已獲原作者許可。取得授權前，本份整合後端與二進位檔僅供擁有者私人審閱，不作正式公開發布。

相關公開研究：https://github.com/LevinAi-arch/rtx-5070ti-laptop-160w-power-limit 。查驗時公開頁面列出 v1.8 及舊核心驅動路徑；此連結是研究與來源脈絡，不能證明本地 2.5.0 PCF 套件的版本出處或授權。

## 上游既有 NuGet 相依套件

本分支沿用 G-Helper 的相依套件，沒有為 GPU 功耗新增 NuGet 套件。

| 套件 | 版本 | 授權／來源 |
| --- | --- | --- |
| FftSharp | 2.2.0 | MIT；https://github.com/swharden/FftSharp |
| HidSharpCore | 1.3.0 | 本地 NuGet metadata 未列明授權；套件作者 James F. Bellinger / InfinityGhost，公開發布前需補核對該 fork 的授權原文 |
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
