# G-Helper GPU 超功耗

將 NVIDIA 筆電 GPU 的功耗控制整合到 G-Helper。能讓筆電的功耗突破原廠設定。譬如說測試用的筆電為RTX5070ti l，原廠設定功耗為140瓦，在這個整合版本當中可以實現180瓦的效能釋放。「風扇與功耗 → 超功耗」，保留原有風扇、效能模式、時脈及硬體監測功能，並補上正體中文狀態、操作說明和去識別化診斷匯出。並且無需重新啟動電腦，無需開啟測試模式。已測試過數款網路遊戲可以正常打開和遊玩（PUBG、永劫無間、R星線上模式）但仍然有小微可能有與網路遊戲反作弊衝突的風險。

**目前版本：0.285.2**

## 下載

- [G-Helper 0.285.2 完整包（Windows x64，含執行元件與功耗後端）](https://github.com/Lii010-Cyrus/-g-helper-gpu-power/releases/download/v0.285.2/GHelper-0.285.2-win-x64.zip)
- [功耗後端](https://github.com/Lii010-Cyrus/-g-helper-gpu-power/releases/download/v0.285.2/GHelper-PowerBackend-0.285.2.zip)
- [完整對應原始碼與建置腳本](https://github.com/Lii010-Cyrus/-g-helper-gpu-power/releases/download/v0.285.2/GHelper-0.285.2-source.zip)

程式與原始碼分開封裝，實測圖直接顯示於頁面。

請見 [驗證紀錄與實測圖庫](#實測畫面與可追溯結果)。

![](images/ghelper-main.webp)

![](images/ghelper-before-power.webp)

![](images/ghelper-after-power.webp)

## 功能

- **直接整合於 G-Helper**：用滑桿選擇 GPU 功耗，拖曳只選值；按「套用並保存」才寫入並核對讀回。
- **依硬體調整範圍**：下限來自這台 GPU 的 ROM 解析結果，上限依型號表決定；不是把開發機的 OEM 值套到所有筆電。
- **不用切換 Windows 測試模式**：不載入舊版 Nvpwr.sys、不關閉簽章強制、不更動 Secure Boot 或 HVCI。
- **支援即時套用**：當本機 MAX 已足夠，套用 PCF 目標不必重新啟動 Windows。首次準備 MAX 或還原 OEM 可能需要重載顯示裝置，會短暫黑屏；結果必須以重新讀回為準。
- **可選自動恢復**：明確保存並勾選後，登入、喚醒或目標被重設時核對並恢復；預設關閉。沿用 G-Helper 原有的系統管理員啟動方式，不額外安裝常駐服務。
- **還原本機 OEM**：先停用自動套用，再移除本工具的 MAX 覆寫、重載並核對；不把所有機器一律還原成 140W。
- **詳細狀態**：區分保存目標、PCF 目標、CURRENT、MAX、實際耗電、溫度、使用率、外接電源、權限、驅動版本、測試模式、簽章強制、Secure Boot 及 HVCI。
- **分享診斷去識別化**：匯出採固定欄位清單，排除序號、完整 PnP 路徑、裝置／開機識別碼、原始後端輸出和私人檔案路徑。

本分支只擴充功耗控制。核心與顯存偏移仍使用原 G-Helper 的 GPU 控制，不另設競爭的超頻功能。

## 型號與滑桿

以下是**候選型號的實驗可選上限**，不是每台機器已驗證的安全或穩定功耗。變壓器、供電、散熱、VBIOS、EC、CPU/GPU 共用功耗與 NVIDIA 驅動都可能限制結果。

| NVIDIA Laptop GPU | 滑桿下限 | 可選上限 | 本分支的實機驗證 |
| --- | --- | ---: | --- |
| RTX 4050 Laptop | 本機解析的 OEM | 140W | 尚未實測 |
| RTX 4060 Laptop | 本機解析的 OEM | 150W | 尚未實測 |
| RTX 4070 Laptop | 本機解析的 OEM | 150W | 尚未實測 |
| RTX 4080 Laptop | 本機解析的 OEM | 225W | 尚未實測 |
| RTX 4090 Laptop | 本機解析的 OEM | **260W** | 範圍與控件測試；未做 260W 電氣實測 |
| RTX 5050 Laptop | 本機解析的 OEM | 140W | 尚未實測 |
| RTX 5060 Laptop | 本機解析的 OEM | 140W | 尚未實測 |
| RTX 5070 Laptop | 本機解析的 OEM | 140W | 尚未實測 |
| RTX 5070 Ti Laptop | 本機解析的 OEM | **180W** | 開發機／影片實測詳見下方紀錄 |
| RTX 5080 Laptop | 本機解析的 OEM | 250W | 尚未實測 |
| RTX 5090 Laptop | 本機解析的 OEM | **260W** | 範圍與控件測試；未做 260W 電氣實測 |

每格以本機 OEM 為起點增加 5W，亦可選擇型號上限。OEM 尚未解析時，畫面會標示參考值，禁止以此寫入。未知型號、桌上型顯卡、多張 NVIDIA GPU 或不明裝置數量採唯讀，不猜測目標裝置。型號辨識成功後，仍必須找到唯一 PCF 路徑、完成 ROM/OEM 解析與實際讀回驗證。

G-Helper 的 ASUS 專用風扇、鍵盤、電池等功能仍取決於上游支援；加入 GPU 型號表不代表支援所有品牌的整機控制。

## 安裝與使用

1. 備份原有 G-Helper 程式及設定，結束其他 GPU 功耗工具。不要同時執行兩份會寫入的 G-Helper。
2. Windows x64；完整包已內含 .NET 10 Desktop Runtime，功耗後端使用 Windows 的 .NET Framework 4.8。本程式不附帶或安裝新的核心驅動。
3. 將程式與 `GHelper.Power/PowerBackend.exe` 放在同一套件的既定目錄，以系統管理員權限啟動。
4. 開啟「風扇與功耗 → 超功耗」，先按「重新偵測」，核對型號、電源與系統狀態。
5. 若 OEM 尚未解析，使用「匯入本機 ROM」選擇**由本機 GPU 匯出**的 ROM；此功能只解析、不刷寫。分享包不附帶個人 ROM 或 NVFlash。若另行配置相容的 ROM 匯出工具，「準備／載入 MAX」亦會嘗試本機解析。
6. 關閉 GPU 負載後，選值並按「準備／載入 MAX」，再按「驗證 PCF」。準備過程可能重載顯示裝置，請先保存工作。
7. 按「套用並保存」，核對 PCF／MAX 與實際功耗。確定需要時，再勾選自動套用；新安裝預設不寫入。
8. 還原時按「還原 OEM」，等待讀回完成；失敗會保留原因，不會假報已還原。

重開機後能否恢復設定，取決於 G-Helper 以管理員權限自動啟動、保存設定與硬體／驅動身分一致、MAX 仍有效等條件。驅動、GPU 或 VBIOS 改變後需重新驗證；程式不會在背景自動重載顯示卡。

## 實測畫面與可追溯結果

分享版已通過 **50 項隔離測試及 13 項 RTX 5070 Ti Laptop 實機檢查**，包括 175/180W 寫入、OEM 140W 還原、MAX 重載及全部七個功能按鈕，過程未重新啟動 Windows。

實機影片抽樣：**PUBG 大廳顯示 155.2W／208 FPS**；《永劫無間》10 秒畫面顯示 **154.6W**。這些是原始監測顯示值。

![](images/pubg-00s.webp)

![](images/pubg-start-150ms.webp)

![](images/pubg-start-300ms.webp)

![](images/naraka-10s.webp)

![](images/naraka-35s.webp)

![](images/naraka-60s.webp)

![](images/furmark-03s.webp)

![](images/furmark-09s.webp)

![](images/furmark-15s.webp)

## 網路遊戲與系統狀態

本分支不修改遊戲或反作弊程式、不注入遊戲、不繞過反作弊檢查。可在無須重開機後維持設定並進行網路遊戲；附圖僅證明錄影當時的遊戲畫面與監測值。

**不能保證所有遊戲、更新版本、驅動和其他工具組合都獲反作弊接受，也不能承諾零封鎖風險。** [BattlEye 官方 FAQ](https://www.battleye.com/support/faq/) 說明測試簽章模式不受支援，亦可能阻擋特定核心驅動；它並未認證本分支。Windows 旗標正常不等同整機已通過安全稽核。

提高功耗可能增加溫度、電流、變壓器負載、噪音和不穩定風險；溫度讀值正常也不能驗證供電元件或長期可靠性。實際耗電會隨場景與 CPU/GPU 功耗分配變化，目標 180W 不代表每一秒都消耗 180W。

## 來源與致謝

- [seerge/g-helper](https://github.com/seerge/g-helper)：本分支基於上游提交 `4ba1a0abf4dfd251b65c0cbda23497df78756bbb`，保留 GPL-3.0 授權與原作者著作權；不是官方發行版。

## 隱私與發布

原始錄影、未遮罩畫面、本機 ROM、登錄備份、PCF/VBIOS 快取、設定、原始日誌和硬體身分不進入分享包。
