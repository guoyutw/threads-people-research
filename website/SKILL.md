# 人物誌系列網站製作 Skill v0.5

僅在 Owner 要製作或維護人物誌系列、餐飲診斷或同系列知識網站時使用；一般人物研究不必製作網站。遵循 [METHOD.md](../METHOD.md) 的證據、隱私及撤回原則；原 Issue、當前核准範圍及經查證的 runtime 才是正式權威。候選設計、研究紀錄、公開封存與部署權限分開。

## 1. 先找成功基線，再開始製作

- 先讀 [網站維護入口](../README.md#人物誌公開網站維護接續)、[品牌基線](releases/2026-11-27-brand/README.md) 及 [計數規格](releases/2026-11-27-views/README.md)。品牌、計數封存僅供歷史參考，不可把當時內嵌資產的 Worker 當作現在部署來源。
- 確認授權環境已有的版本固定字型原檔、授權、WOFF2 分片與子集腳本、共用 CSS、favicon、版型及部署資產，再決定需補哪些新內容。若 locator 不明，以現有授權歷史檢索精確搜尋識別詞 `people-and-ideas-public`，核對找回的原工作區，不猜路徑或重下載。原工作區內 `font-upstream-pinned/`、`brand-hotfix-20261127/`、`static-assets-migration-20261128/`、`sylvan-font-full-source.py`、`sylvan-font-coverage-delta.py` 已於本輪確認存在；使用前核對適用版本與實際內容。私人工作區完整路徑、資料及憑證不放進公開 Repo。
- 新案例優先在獨立候選目錄重用必要且已授權的資產，不覆蓋既有文章，不重新建構整套設計，不以歷史資產重用繞過撤回或隱私限制。

- 技術資產重用不等於設計與編輯重用。對照既有成功版本的實際 HTML、手機/桌面畫面、互動及編輯修訂，不只比對字型與 CSS。優先檢查 `sylvan-release-20261128-v07/` 內的 index.html、preview-375/1440.png、editorial-edits.json、verify-receipt.json、live-receipt.json；本輪已確認檔案存在並讀回本機驗收收據（375/1440px、字型、主題切換、分享、來源及舊錨點 PASS）。實際畫面與編輯內容須在下次製作時定向閱讀，不能用收據冒充已完成比較。以適用的設計成果為起點，不機械複製其他人物內容或不必要的功能。

## 2. 原始素材取得

- 素材已在 Google Drive 時，優先用當前 actor 已授權的 Drive connector。若一般關鍵字搜尋失敗，按實際資料夾名稱、folder MIME type、父資料夾 ID 縮小定位；確認 folder ID 後才列出其子項，檢查檔名、MIME、來源及需要的範圍。
- 格狀預覽可用來選照片，但不是原始素材交付。對儲存型 JPEG 等，確認 metadata 後使用 connector 支援的原始檔案 fetch（本次 ChatGPT 報告使用 download_raw_file=true、include_base64=false），取得實際可用的 materialized bytes；不要把整張圖的 Base64 放進上下文，不把縮圖假裝原圖。不同 actor 須核對自己的工具契約與授權。
- 如需跨環境，使用 [Home 工具效率／Cross-environment artifact handoff](https://github.com/guoyutw/lulumi-home/blob/main/skills/tool-use-efficiency/SKILL.md) 的既有方法與完整性驗證。點擊下載不代表檔案落地；未找到實際檔案須標 UNKNOWN、先對帳，不盲目重下載。公開使用圖片前另核對來源、權利及授權範圍。

### 第三方照片與視覺證據

- 本機研究與公開使用分開。保留來源頁、拍攝／發布時間、檔案識別與授權狀態；下載成功、公開可見或 AI 可讀，不等於可轉載、改作、內嵌或 hotlink。使用權未確認時原圖留研究區，不進公開部署目錄，也不讓候選的按需載入繞過公開使用 HOLD；可保留合法的原始來源頁連結及有根據的文字觀察。確定公開用途與權利後才解開該 gate。
- 優先在本機對選定照片做有限範圍的逐張分析，記錄客觀可見、診斷推論與不能確認事項；區分照片當時與今天現況，不從畫面斷言客流、成本、回訪、營運成效或未見部分。使用其他 Agent 時依 Home Tool Use Efficiency 的本機分析及有界回傳原則，勿把整批照片或冗長報告搬進主對話。

## 3. 系列品牌與渲染

- 標題與品牌字：獅尾四季春加糖 Swei Spring Sugar CJK TC SemiBold 600；正文、引文與一般介面：宙黑體 ZevHeiTC-F Web。重用原先固定版本、同源 WOFF2 分片與 OFL 授權/NOTICE。
- 米白 #f6f2e9、深藍 #1d3550；保留深淺色模式、手機優先閱讀與共用「人」字 favicon（SVG/PNG/ICO）。新案例有獨立 OG 分享封面（既有規格 1200×630），標題、描述、canonical、分享資產及對應網址要一致；不以過去人物專屬封面代替新內容。
- 先從候選內容取得實際需要的字元，核對原字型 cmap、現有分片及 unicode-range，再補缺少的字元；不要只複製 CSS 的 font-family 就宣稱套用成功。保留預期的特殊符號備援，其他缺字與替代字型明確記錄。
- 在真正 Chromium 渲染中驗證字型資源實際載入、字元覆蓋、實際使用字型（適用時 CDP CSS.getPlatformFontsForNode）、手機及桌面（既有參考 375/1440px）、深淺色、水平溢出、圖片與互動。目視檢查實際候選頁面；不能以程式碼存在代替畫面驗收。圖片及 favicon/OG 須檢查實際資產與對應 MIME；無法檢查的平台快取或真機標明未驗證。
- 若隔離測試禁止 file:// 導航，且既有 Playwright 能力及授權允許，可用 set_content 驗證獨立 HTML 內容和互動。這不是本機檔案路徑授權的繞道；不能證明相對資產、正式路由、HTTP 標頭、分享預覽或部署正常。需要驗證這些項目時使用已授權的本機/正式 HTTP 路徑，不能放寬測試限制。

### 字型子集：覆蓋與成本一起驗收

- 先按實際字型角色計算缺字差集，核對既有同版本資產的 cmap、unicode-range、字重及來源 SHA；優先重用足夠覆蓋的最少分片，避免每次只補少量字卻重新解碼整個大型 WOFF2。記錄重用前後總 bytes、字型 bytes、請求數，並在可行時檢查實際頁面載入量；檔案集合膨脹不等於瀏覽器必定下載全部資產。按缺字、重用成本及實際需求選擇，不設無證據的通用大小上限。
- 大型 WOFF2 子集化反覆停滯時，先保留有界 faulthandler 診斷與原 Job，核對輸入版本、執行環境及部分產物，停止相同參數的盲目重試。若需要新解法，優先核對同固定版本原始 TTF、已驗證的分片或獨立子集工具；TTF、HarfBuzz 等必須實際驗證後才可成為成功路徑，不能只因來源存在就宣稱修復。獨立候選測試，不更動正式字型或擅自安裝／升版。
- 可跨作品重用的字型基線應包含固定版本原檔／授權、已驗證分片、每份 cmap 與 SHA、CSS 對應及可重跑子集腳本；新增文章只處理差集。完整驗收需同時涵蓋缺字、CSS unicode-range、Chromium 真正使用的字型、可接受的資產與載入量及來源一致性，不以功能測試 PASS 取代字型驗收。

### 已驗證的品牌字型建置路徑（FoodLab v0.5）

- 標題：優先使用已取得且核對版本/SHA/OFL 的官方原始 TTF，直接從本次標題與品牌文字的實際 Unicode 集合製成 WOFF2；不再預設對大型完整 WOFF2 做二次子集化。正文：以既有同版本、已驗證的小型 WOFF2 為來源，取 CSS unicode-range 與實際 cmap 交集，依 SHA 去重，選擇能覆蓋尚未分配字元的合適分片；小檔可直接重用 bytes，大檔依需要再裁切，產生只宣告實際分配字元的 CSS。勿將原始 TTF 或無關分片放入發布目錄。
- 從所有候選頁面按實際 CSS 字型角色收集字元，另納入按鈕、主題切換、試算器、互動後文字及其他動態顯示字元。空白和明確允許的系統 Emoji 例外須記錄。每份產物讀回 cmap，驗證需求字元全集、字重/字型識別、CSS unicode-range、來源/輸出 SHA 與實際 Chromium 字型；不因內容改動而省略必要覆蓋檢查。
- 原任務可重用定位：在既有網站工作區下的 `restaurant-diagnosis-001-v05/`，先讀 `optimize-v05-fonts.py`、`font-final-receipt.json`、`optimized-font-receipt.json`、`release-v05-verify-receipt.json`、`verify-release-v05.py`，使用 `font-sources/` 與已驗證原分片。歷史腳本固定輸入 public/、輸出 release-v05/ 且拒絕覆蓋既有 release；不得直接重跑於原成品。下次按新任務實際輸入、角色與路由適配至獨立候選目錄。原始標題字型為 [固定 upstream tree](https://github.com/max32002/swei-spring/tree/39c230c04db96a69326d286838713ca6e18038ff) 的 `CJK TC/SweiSpringSugarCJKtc-SemiBold.ttf`，成功收據記載 SHA-256 `edeeaba8fc99062d0ee59c57dbd5b173e17653f95b954641f7a239538901a763`；正文兩個歷史缺字來源為同固定版本 `t0/gf_103.woff2`，本機名 `t0-gf_103.woff2`，收據 SHA-256 `cc1633dc134bf044cb644d32a83993c6ac8ebac4709b85173cf808f9493eb340`。這些是重用 locator，實際使用前仍核對 bytes，不因有原檔就重新下載。
- 該成功腳本以檔案大小排序的貪婪方式選正文分片，12,000 bytes 以下直接複用，較大分片才子集化；FontTools 使用 lazy TTFont、關閉 layout closure/hinting 並省略部分 layout/vertical tables。這些是此繁中橫排候選的實測設定，不是所有字型、文字系統、變體、直排或連字的通用規則；換用途須驗證必要 shaping/字重/渲染，不硬套 12,000 bytes 或此一字元集合。75 份字型資產不是已證明最佳請求數；未量測真實手機網路下載量，不宣稱已達全站效能最優。若現成流程已滿足需求，不為追求理論最佳而重新開字型工具研究。

### 設計與編輯驗收：保留閱讀價值

- **首要目標是讀得爽、讀完有學到東西，不是文章越短越好。** 先讀 [METHOD.md 的編輯目標](../METHOD.md#編輯目標讀得爽也確實有學到東西)，以可核對且獲准使用的原文、故事、數據、作者個性與完整推論為核心；編者補充脈絡、解讀及應用，不全面重寫或冒充原話。優先對介面、重複與制式表達做減法，不設任意篇幅上限；保留有實質閱讀與理解價值的細節。以真實手機閱讀確認知識豐富度與閱讀流暢度，圖表及互動只為增加理解或應用價值。
- 對照 Sylvan v0.7 的章節黏附導覽、手動深淺色切換、系列配色及減法重構成果，逐項確認本案例是否需要、已重用或有意識省略，避免無意退化。章節短、內容簡單時不必硬加導覽；已有適用的手動主題切換應驗證實際操作。
- 依 [METHOD.md](../METHOD.md) 的陌生讀者獨立可讀性：先讓讀者理解店家背景、核心問題及真實證據，再呈現診斷推論、適用限制與可做的改善。避免制式 AI 語句、過多卡片、裝飾和重複警語；保留必要脈絡、來源、不確定性，以及真正幫助理解的圖表或互動試算。計算假設、單位、輸入及結果須可理解，不把推論寫成店家已驗證事實。這是 Owner 的案例回饋轉成的工作方向，不是已證實對所有讀者有效的設計。
- 對候選頁做手機閱讀與實際互動驗收；如原任務已要求獨立 Review，沿用同一任務/版本及現有 review gate，不重送未知請求、不把部署成功或 Owner 單次回饋當成審查通過。

## 4. 部署沿用 Static Assets 基線

- 以 README 記載的 2026-11-28 asset-first 遷移及其原收據為基線，先核對正式 runtime；`run_worker_first: false`、HTML/圖片/字型/favicon/OG 等靜態資源由資產層供應，Worker 只處理必要動態路徑。不得以 11-27 內嵌資產 Worker 直接回滾或部署。
- 若維護既有帶計數的站點，沿用原 D1 與獨立 slug 定義；不重設既有資料、不讓計數失敗阻斷文章閱讀、不虛構數字。候選頁不發正式累加請求。獨立且不需要計數的知識站優先純 Static Assets，不無故新增 D1、動態 API 或 Worker 計數；保持既有安全、撤回、路由與資料契約。
- 僅在有正式部署授權時，檢查當前配置/manifest/路由與回滾目標、既有文章與資產不退化、手機畫面、正確計數語意、計數失敗時核心閱讀仍可用；採可控的依賴失敗測試，不故意耗盡正式額度。撤回資料不放入靜態資產或可公開存取的舊版本；故障不能導致撤下內容重新曝光。架構或額度等重大改變才使用 [Home 部署架構檢查](https://github.com/guoyutw/lulumi-home/blob/main/skills/deploy-architecture-check/SKILL.md)。
- 保存候選/發布/部署收據與版本，回報真正驗證的項目與 UNKNOWN，不將單純候選渲染當作正式上線。

### 本機優先的交付路徑

- 原始素材和候選成品已在授權 Windows 工作區時，先在同一環境建置、檢查及驗收，只回傳必要文字、版本、路徑、SHA-256、驗收結果和例外。若 Owner 已另行核准網站部署及該 URL 交付，使用現有本機 CLI 直接發布，由 Owner 開啟正式頁；不為交付而搬整個網站、截圖或字型到 ChatGPT，也不把 URL 代替未同意的檔案交付。
- Wrangler 不在 PATH 時先定位並核對既有 CLI 版本及授權登入身分。本次報告使用既有 4.151.0；npm exec --offline 曾觸發安裝，不假設離線旗標保證不安裝。避免重裝、升級、重登入或改動全域 PATH；PowerShell 使用正確引號，Python 中文輸出適用時用 -X utf8。
- 核對 manifest、正式 HTTP/MIME、必要資產 bytes/SHA、首頁/案例頁及不存在路由的預期結果。若一般 HTTP client 403，保留原結果、檢查是否為公開頁及預期的 client 差異；可在授權公開站用正常瀏覽器路徑驗證，不繞過驗證、登入、私有資源或安全限制。不同 UA 的結果不證明 403 根因；若頁面使用者實際受阻，仍是待解缺口。不要為了驗收再部署一次。
- 上傳逾時先核對原目的地與成品，不盲重試。DOM.setFileInputFiles 明確 Not allowed 即停止該上傳路徑；只有另行核准且符合原任務的獨立交付才可採用。共用方法參考 [Home 工具使用效率](https://github.com/guoyutw/lulumi-home/blob/main/skills/tool-use-efficiency/SKILL.md) 的 Cross-environment artifact handoff。

## 5. 本次萃取的證據範圍

- 來源：[餐飲診斷 001，Issue #3](https://github.com/guoyutw/threads-people-research/issues/3)，Owner 提供的 2026-12-03 操作報告。其報告指出 Drive 資料夾定位、原始 JPEG 取得、背景分頁恢復、歷史識別詞找回工作區及 set_content 內容/互動驗證成功。這些是原任務回報，非本 Skill 編輯者的重跑結果。
- 本輪獨立讀回原工作區目錄與 2026-11-28 Static Assets 部署收據，確認前述資產/腳本存在及歷史遷移紀錄。並未檢驗全部字型 bytes 或執行舊腳本；新版字型子集、實際字型渲染、Windows 瀏覽器下載落地、正式餐飲診斷頁路由及發布仍未驗證。歷史遷移收據在當時 Worker 429 下確認核心頁可讀；正式 410 與計數恢復在該收據仍待核，不當成當前狀態。
- 本 Skill 只沉澱方法，沒有重新下載字型、發布新案例或改動 Cloudflare。

### 2026-12-04 補充：餐飲診斷室 001 已交付版本

- 原任務仍為 Issue #3；本機 `restaurant-diagnosis-001-v03/deploy-foodlab-receipt.json` 已讀回：version `f74cd166-6c86-41a8-826b-8be756ddb4ba`，31/31 資產 SHA 相符、頁面 HTTP 200、未知路由 404、nonbrowser HTTP 403、owner_authorized=true、real_phone=not_tested。另讀回 wrangler.json，獨立 foodlab Worker、純 Static Assets、run_worker_first=false，無新增 D1/API binding。這是歷史部署收據，不是本輪重新實測 runtime；不含帳號 ID 或憑證。Owner 報告本輪成功以本機建置/部署、最小文字回傳及手機網址交付，未實體化成品。手機意見屬於後續 Owner 閱讀回饋，並不改寫原收據的真機未測狀態。
- Owner 報告字型滿意、圖表/試算有價值，但整體太花、AI 味重，背景與核心問題不突出，Sylvan v0.7 的導覽/手動主題/配色/減法成果未完整沿用；不能因技術資產 PASS 即宣稱編輯驗收 PASS。既有 AGY R1 仍依原任務核對，本輪未讀其結果或重派，不記為通過。
- 跨環境實體化造成對話撞上限的根因、Drive 逾時交付與分享對話全文恢復均未確認。4 MiB 輸出上限屬原任務報告，不當成所有工具或上下文的通用上限。未重做大型傳輸、未改權限、未重新部署、未改動原人物誌網站。

### 2026-12-04 補充：FoodLab v0.5 候選的技術證據（Issue #3）

- 原 Job `job-1796322145364-azfl7g` 已讀回 failed/timedOut=true，45 秒硬上限，faulthandler 顯示 FontTools subset → _prune_pre_subset → _reconstructGlyf → _decodeGlyph → _decodeCoordinates → _decodeInstructions → unpack255UShort；環境路徑顯示 Python 3.14。報告所述 7,453,156 bytes WOFF2 與 42,864 cmap 映射屬原任務資料。停滯位置已知，確切根因仍 UNKNOWN，不宣稱 FontTools、Python 或該檔本身有缺陷。
- 原來源查詢 Job `job-1796322233722-hyhpyj` 已完成 exit 0：官方 [swei-spring 固定 Git tree](https://github.com/max32002/swei-spring/tree/39c230c04db96a69326d286838713ca6e18038ff) 中 `CJK TC/SweiSpringSugarCJKtc-SemiBold.ttf` 為 26,680,064 bytes，並列出 WOFF 12,353,044 bytes 及 WOFF2 7,453,156 bytes；只確認來源存在，尚未驗證 TTF bytes、子集執行或渲染。本輪讀回 `font-extra-receipt.json`：標題仍缺 23 字、正文缺「苔、蹲」；報告已定位正文來源 t0/gf_103.woff2，尚未實測補齊。原任務回報資產從約 1.31 MB 增至 5.79 MB，尚未重新量測。未將完整字型複製當成最佳化。
- 原功能測試 Job `job-1796322218391-b2k836` 已完成 exit 0，375／1440px × 深／淺四組通過主題切換、sticky、試算、無水平溢出、無預設外部請求；另有候選原圖載入測試 PASS。收據明示 scope=functional browser check, font coverage checked separately、physical_phone=not_tested，不能推論正式頁或照片使用權通過。
- `photo-use-status.json` 已讀回：6 張研究照片，候選按需載入原始網址、公開使用權 UNKNOWN、deploy_gate=HOLD。AGY 視覺分析原 Job `job-1796321820923-hv1m7a` exit 0，但本輪有界讀回遭截斷；逐張分析的 6/6 完整性依原任務回報及收據，非本輪重新逐張驗證。圖片年代、權利、店家當前營運與成效須分開。
- 本輪只整理方法與核對原收據，未重跑 Job、未下載字型、未改候選 HTML、未做新版獨立成品 Review、未部署或重新核實正式 runtime。正式 v0.4 是交接回報，不是本輪查核的當前版本。

### 2026-12-04 後續成功收據：FoodLab v0.5 字型修復

- 前段的 WOFF2 逾時及缺字是較早歷史證據，已由此候選成功路徑接續，不是目前候選仍缺字的宣告。本輪讀回上述腳本與收據：`font-final-receipt.json` 記錄 23 個標題缺字由固定 TTF 產出、正文「苔、蹲」由 t0-gf_103.woff2 補齊；`optimized-font-receipt.json` 記錄標題 214、正文 857 個不同需求字元、missing 空字串，系統 Emoji 例外；標題 WOFF2 42,908 bytes，整站資產 5,798,405 → 1,459,924 bytes（減少約 74.8%），共 75 個字型檔。
- `release-v05-verify-receipt.json` 記錄 passed=true、all_chinese_rendered_custom=true，375/1440px × 深/淺四組的實際自訂字型、主題切換、sticky、試算、無水平溢出及無預設外部請求均通過；6/6 按需遠端照片載入成功。這是原任務本機候選收據，不是本輪重跑、獨立審查或正式 runtime 驗證。第三方照片權利收據仍為 UNKNOWN、部署 gate HOLD；Owner 回報 R2 已派送，本輪未讀回其結果、不重派。未修改字型、候選頁或正式站，未驗證 HarfBuzz 或大型 WOFF2 逾時的精確根因。
