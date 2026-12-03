# 人物誌系列網站製作 Skill v0.1

僅在 Owner 要製作或維護人物誌系列、餐飲診斷或同系列知識網站時使用；一般人物研究不必製作網站。遵循 [METHOD.md](../METHOD.md) 的證據、隱私及撤回原則；原 Issue、當前核准範圍及經查證的 runtime 才是正式權威。候選設計、研究紀錄、公開封存與部署權限分開。

## 1. 先找成功基線，再開始製作

- 先讀 [網站維護入口](../README.md#人物誌公開網站維護接續)、[品牌基線](releases/2026-11-27-brand/README.md) 及 [計數規格](releases/2026-11-27-views/README.md)。品牌、計數封存僅供歷史參考，不可把當時內嵌資產的 Worker 當作現在部署來源。
- 確認授權環境已有的版本固定字型原檔、授權、WOFF2 分片與子集腳本、共用 CSS、favicon、版型及部署資產，再決定需補哪些新內容。若 locator 不明，以現有授權歷史檢索精確搜尋識別詞 `people-and-ideas-public`，核對找回的原工作區，不猜路徑或重下載。原工作區內 `font-upstream-pinned/`、`brand-hotfix-20261127/`、`static-assets-migration-20261128/`、`sylvan-font-full-source.py`、`sylvan-font-coverage-delta.py` 已於本輪確認存在；使用前核對適用版本與實際內容。私人工作區完整路徑、資料及憑證不放進公開 Repo。
- 新案例優先在獨立候選目錄重用必要且已授權的資產，不覆蓋既有文章，不重新建構整套設計，不以歷史資產重用繞過撤回或隱私限制。

## 2. 原始素材取得

- 素材已在 Google Drive 時，優先用當前 actor 已授權的 Drive connector。若一般關鍵字搜尋失敗，按實際資料夾名稱、folder MIME type、父資料夾 ID 縮小定位；確認 folder ID 後才列出其子項，檢查檔名、MIME、來源及需要的範圍。
- 格狀預覽可用來選照片，但不是原始素材交付。對儲存型 JPEG 等，確認 metadata 後使用 connector 支援的原始檔案 fetch（本次 ChatGPT 報告使用 download_raw_file=true、include_base64=false），取得實際可用的 materialized bytes；不要把整張圖的 Base64 放進上下文，不把縮圖假裝原圖。不同 actor 須核對自己的工具契約與授權。
- 如需跨環境，使用 [Home 工具效率／Cross-environment artifact handoff](https://github.com/guoyutw/lulumi-home/blob/main/skills/tool-use-efficiency/SKILL.md) 的既有方法與完整性驗證。點擊下載不代表檔案落地；未找到實際檔案須標 UNKNOWN、先對帳，不盲目重下載。公開使用圖片前另核對來源、權利及授權範圍。

## 3. 系列品牌與渲染

- 標題與品牌字：獅尾四季春加糖 Swei Spring Sugar CJK TC SemiBold 600；正文、引文與一般介面：宙黑體 ZevHeiTC-F Web。重用原先固定版本、同源 WOFF2 分片與 OFL 授權/NOTICE。
- 米白 #f6f2e9、深藍 #1d3550；保留深淺色模式、手機優先閱讀與共用「人」字 favicon（SVG/PNG/ICO）。新案例有獨立 OG 分享封面（既有規格 1200×630），標題、描述、canonical、分享資產及對應網址要一致；不以過去人物專屬封面代替新內容。
- 先從候選內容取得實際需要的字元，核對原字型 cmap、現有分片及 unicode-range，再補缺少的字元；不要只複製 CSS 的 font-family 就宣稱套用成功。保留預期的特殊符號備援，其他缺字與替代字型明確記錄。
- 在真正 Chromium 渲染中驗證字型資源實際載入、字元覆蓋、實際使用字型（適用時 CDP CSS.getPlatformFontsForNode）、手機及桌面（既有參考 375/1440px）、深淺色、水平溢出、圖片與互動。目視檢查實際候選頁面；不能以程式碼存在代替畫面驗收。圖片及 favicon/OG 須檢查實際資產與對應 MIME；無法檢查的平台快取或真機標明未驗證。
- 若隔離測試禁止 file:// 導航，且既有 Playwright 能力及授權允許，可用 set_content 驗證獨立 HTML 內容和互動。這不是本機檔案路徑授權的繞道；不能證明相對資產、正式路由、HTTP 標頭、分享預覽或部署正常。需要驗證這些項目時使用已授權的本機/正式 HTTP 路徑，不能放寬測試限制。

## 4. 部署沿用 Static Assets 基線

- 以 README 記載的 2026-11-28 asset-first 遷移及其原收據為基線，先核對正式 runtime；`run_worker_first: false`、HTML/圖片/字型/favicon/OG 等靜態資源由資產層供應，Worker 只處理必要動態路徑。不得以 11-27 內嵌資產 Worker 直接回滾或部署。
- 瀏覽計數沿用既有 D1 與獨立 slug 定義；不重設既有資料、不讓計數失敗阻斷文章閱讀、不虛構數字。候選頁不發正式累加請求。保持既有安全、撤回、路由與資料契約。
- 僅在有正式部署授權時，檢查當前配置/manifest/路由與回滾目標、既有文章與資產不退化、手機畫面、正確計數語意、計數失敗時核心閱讀仍可用；採可控的依賴失敗測試，不故意耗盡正式額度。撤回資料不放入靜態資產或可公開存取的舊版本；故障不能導致撤下內容重新曝光。架構或額度等重大改變才使用 [Home 部署架構檢查](https://github.com/guoyutw/lulumi-home/blob/main/skills/deploy-architecture-check/SKILL.md)。
- 保存候選/發布/部署收據與版本，回報真正驗證的項目與 UNKNOWN，不將單純候選渲染當作正式上線。

## 5. 本次萃取的證據範圍

- 來源：[餐飲診斷 001，Issue #3](https://github.com/guoyutw/threads-people-research/issues/3)，Owner 提供的 2026-12-03 操作報告。其報告指出 Drive 資料夾定位、原始 JPEG 取得、背景分頁恢復、歷史識別詞找回工作區及 set_content 內容/互動驗證成功。這些是原任務回報，非本 Skill 編輯者的重跑結果。
- 本輪獨立讀回原工作區目錄與 2026-11-28 Static Assets 部署收據，確認前述資產/腳本存在及歷史遷移紀錄。並未檢驗全部字型 bytes 或執行舊腳本；新版字型子集、實際字型渲染、Windows 瀏覽器下載落地、正式餐飲診斷頁路由及發布仍未驗證。歷史遷移收據在當時 Worker 429 下確認核心頁可讀；正式 410 與計數恢復在該收據仍待核，不當成當前狀態。
- 本 Skill 只沉澱方法，沒有重新下載字型、發布新案例或改動 Cloudflare。
