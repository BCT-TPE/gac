# CHANGELOG

GAC × MDO Platform prototype 的更新與推送紀錄，最新的在最上面。每次推送都要先在這裡新增一筆，跟著同一次 push 一起推上去。

## 2026-12-24

**新增 design-system.html：套用 design-system-kit 的新外觀版本**
- 新增一個獨立檔案 `design-system.html`。原本的 `index.html` 不變，兩版可以並排比較。
- 整頁改用 design-system-kit 的 `ds-` 元件和 tokens。kit 的 CSS 和 JS 已內嵌在檔案裡，直接打開就能看，不用另外下載 kit。
- 除了 Application，另外四頁（Users、User Group、Provisioning、Attributes）也照 DEV 資料改成新外觀。User Group 頁拿掉重複的 Reset；Provisioning 的 Approve 和 Reject 改成並排的按鈕，並加上狀態顏色。
- Existing App 清單改成跟 Ted 的 mock 一致，共 4 個 App：Config BOM、Bonded Warehouse、Platform、Reservation。每列顯示「名稱 (key)」和「Mapped to N applications / Not mapped yet」。
- 建立視窗：MDO App 的設定改成縮排在 Role Source 卡片下方，左邊有一條線；Use an existing App 和 Create a new App 改成 segment 切換。
- 卡片的 Role Source 旁標示「Built-in App」或「Custom App」。
- Built-in App 的詳細頁加上 Change App：先選要換成的 MDO App，再確認會被解除綁定的 Group。
- Edit Roles 刪除已存在的角色時，會先跳確認視窗，列出會被解除綁定的 Group。
- 加上 Lapsed scope（照 mock）：失效的 scope 會被劃掉並標「(Lapsed)」；只剩失效 scope 的角色標「No active permissions」；Edit Roles 打開時會自動取消勾選，並顯示提示。示範資料在 MDO Dealer Portal：ADMIN 多一個 `legacy:retired:read`，另新增 RETIRED_ONLY 角色。

**推送：** BCT-TPE/gac `main`

## 2026-12-23

**新增 CHANGELOG.md**
- 補上先前三次更新與推送的紀錄。之後每次推送都會同時更新這份檔案。

**推送：** BCT-TPE/gac `main`

## 2026-12-23 · a882d3e

**MDO 角色移到第 2 步，左右分欄編輯**
- Role Source 和 MDO App 改成卡片；選 MDO Platform 後才顯示「Cannot be changed after creation」，之後再併進黃色警告。
- Create a new App 的警告只留一句，拿掉 Learn more。
- 新建 MDO App 時分兩步：第 1 步基本資料，第 2 步角色。兩步的對話框都固定 840px 寬，步驟指示放右上。
- 第 2 步左側是角色清單，滑過才出現刪除；右側依序是 Role name、Start from template、Scopes，標籤在欄位上方。
- 範本選單加搜尋，展開高度切齊 footer，選單裡顯示標籤。
- 補回 demo 的 scope 清單內容：說明、代碼（等寬字體）、Data scope 說明、篩選（All / Read / Write & Admin / Data-scoped / Selected）、Expand all / Collapse all、每個 module 的全選勾選框與「N / M selected」、底部已選數量。
- 角色名稱、範本、App key、503 等文案改回 demo 原文。
- General 頁：「App roles」、「No roles defined yet.」，並依 App 類型顯示「Changes are saved to MDO straight away.」或「Roles of an existing MDO App are read-only in GAC.」。
- Cancel 移到對話框左下；拿掉左下的「N roles, M scopes」。
- 防呆：目前的角色沒填完名稱或 scope，就不能再新增角色。

**推送：** BCT-TPE/gac `main`（這個 repo 的第一次推送，連同下面兩筆一起推上）

## 2026-12-22 · c435ebd

**改成 MDO App 模式並加入角色編輯**
- MDO App 分成「使用既有 App」（角色唯讀）和「建立新 App」（App key 以 gac- 開頭，自己定義角色和 scope）。
- 自建 App 在 General 頁可以 Edit Roles；內建 App 唯讀。

**推送：** yu-bct/GAC_MDO `main`（GitHub Pages：https://yu-bct.github.io/GAC_MDO/）

## 2026-12-18 · bbcc84d

**第一版 demo 頁**
- Application 新增 Role Source「MDO Platform」，含建立、User Group、General、失敗與重試等流程。
- 左下角「Prototype 情境」可以切換成功、409、400、503、MDO 建立失敗等情況。

**推送：** yu-bct/GAC_MDO `main`
