# 給 Antigravity：第三輪（霧山峠新圖）

第二輪你已經改好了，這次只做下面的差異。**只改這些，改完列出動了哪些地方。**
圖片 Claude 已經放進 `img/`：新增 19 張，`kiriyama-v68`、`kiriyama-clay`、`kiriyama-wire`、`kiriyama-ao` 4 張已換成新算圖（檔名不變，不用改引用）。

## 1. 刪除棄用的圖
作者已經不用這幾張。請刪掉 `img/` 裡的檔案，也移除 `index.html` 所有引用：
- `kiriyama-crest.webp`
- `kiriyama-guards.webp`
- `kiriyama-v38.webp`
- `kiriyama-v67.webp`

「拆開來看」的 Final 現在用 `kiriyama-v67.webp`，改成 `kiriyama-v68.webp`。

## 2. 首頁霧山峠卡片
`card: 'img/kiriyama-crest.webp'` 改成 `card: 'img/kiriyama-angle-approach.webp'`，拿掉原本的裁切位置設定。

## 3. 「四個版本」
順序改成 v26 → v36 → v50 → v68，預設停在 v68。
v36 用 `img/kiriyama-v36.webp`，標籤 `v36`。

## 4. 新增「多角度」區塊
放在白模比較之後、製作過程之前。第 1 張整排大圖，其餘 4 張 2 欄（手機 1 欄），比例 16:9：
- `kiriyama-angle-approach`：從坡道往上看大櫓門和見張櫓
- `kiriyama-angle-overlook`：上層平台看大櫓門
- `kiriyama-angle-gate`：大櫓門石垣近看
- `kiriyama-angle-checkpoint`：關所木門和篝火
- `kiriyama-angle-stairs`：町屋旁的石階

## 5. 「細節」區塊改寫
拿掉 crest 和 guards，改成 4 張可切換「成品／白模／線模」的卡片，沿用《逆雨》角色卡的 `charCards` 元件，卡片 16:9，預設停在成品：
- 唐破風和草摺：`kiriyama-detail-karahafu-final / -clay / -wire`
- 大櫓門屋頂：`kiriyama-detail-roof-final / -clay / -wire`
- 關所道具：`kiriyama-detail-props-final / -clay / -wire`
- 茶屋屋頂壓石：`kiriyama-detail-teahouse-final / -clay / -wire`

後面放兩張單圖（不用切換）：
- `kiriyama-detail-flagstone`：石板路和石垣
- `kiriyama-stable`：三格馬廄和前院的雞（沿用舊檔）

桌機 2 欄，手機 1 欄。

## 不要動
配色、字體、第二輪已改好的部分、模組資產和單件資產、《逆雨》頁。

## 改完檢查
- 寬度 1440 和 390 各看一次，不能有橫向捲軸。
- 細節卡片切換、版本切換、放大檢視都正常。
- 搜尋 `index.html`，確認沒有任何指向不存在檔案的圖片路徑。
