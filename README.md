# escape-day

## 中文

「密室一日遊」：在台灣任何一個縣市，挑評價高、難度中手到高手的密室，把一天排好幾場，算出每段路七種交通方式各要多久、哪個最快、來不來得及，再推薦沿路的知名美食與住宿。

這個 repo 本身不部署，只負責把兩個子系統綁在一起，並放整套的上線 SOP。

### 子系統

| 子系統 | 做什麼 | 部署到 |
|---|---|---|
| [escape-day-backend](https://github.com/<你的帳號>/escape-day-backend) | Flask API：Google 登入與白名單、密室資料、行程、即時查 Google（地點、評論、路線、美食、住宿）與 PTT 心得標題 | Render（新加坡）＋ Neon Postgres（新加坡） |
| [escape-day-web](https://github.com/<你的帳號>/escape-day-web) | 純靜態前端：縣市總覽、密室清單與評論、排行程（日曆）、規劃結果與地圖 | Cloudflare Workers |

兩個子系統怎麼設計、為什麼這樣設計，寫在各自 README 的「專案報告」；本機開發的步驟也在那裡。

### 使用方式

連子模組一起 clone：

```powershell
git clone --recurse-submodules https://github.com/<你的帳號>/escape-day.git
```

已經 clone 了、但子模組資料夾是空的：

```powershell
git submodule update --init
```

★ clone 下來的子模組停在某一個 commit 上（detached HEAD）。要在子模組裡改程式，先切到分支：

```powershell
cd escape-day-backend
git switch main
```

子模組 push 之後，meta repo 要記下子模組的新 commit，不然別人 clone 到的還是舊版：

```powershell
cd ..
git add escape-day-backend escape-day-web
git commit -m "更新子模組"
git push
```

★ `.gitmodules` 用相對網址（`../escape-day-backend.git`）：三個 repo 放在同一個 GitHub 帳號下就不用改。repo 改名的話，`.gitmodules` 也要跟著改。

### 上線 SOP

★ 為什麼 SOP 放在這裡：上線要動到七個地方（GitHub、Neon、Google Cloud、Render、Cloudflare、cron-job.org，加上 index.html），而且彼此要填對方的網址與金鑰。只看單一子系統的 README 會不知道順序。照 Part A 到 Part K 的順序做，每一步要用的值都已經在前面拿到了。

★ 這些事只能你自己做：註冊帳號、在 Google Cloud 綁信用卡、建立金鑰、把金鑰貼到 Render。祕密的值只貼在 Render 的環境變數與本機的 `.env`，不要寫進程式，也不要 commit。index.html 裡的 Google Client ID 與地圖「瀏覽器」金鑰例外：這兩個本來就會出現在網頁上。

★ 下面的 `<前端網址>`、`<後端網址>`、`<JOB_TOKEN>` 是代稱，換成你自己的值。網址一律含 `https://`、不帶路徑、結尾沒有斜線。

#### Part A. 建立 repo 與推送

1. 在 GitHub 建三個**空的** repo（不要勾 README、.gitignore、License）：`escape-day`、`escape-day-backend`、`escape-day-web`。公開或私人都可以：程式裡沒有祕密，Render 與 Cloudflare 也都能部署私人 repo。
2. 先推兩個子系統，最後推 meta repo。meta repo 記的是子系統的 commit，那些 commit 要先存在 GitHub 上：

   ```powershell
   cd escape-day\escape-day-backend
   git remote add origin https://github.com/<你的帳號>/escape-day-backend.git
   git push -u origin main
   cd ..\escape-day-web
   git remote add origin https://github.com/<你的帳號>/escape-day-web.git
   git push -u origin main
   cd ..
   git remote add origin https://github.com/<你的帳號>/escape-day.git
   git push -u origin main
   ```

3. 在 GitHub 打開 `escape-day`，點 `escape-day-backend` 那一列，應該會跳到 `escape-day-backend` 這個 repo 的那個 commit。

#### Part B. Neon 資料庫

1. 到 [neon.com](https://neon.com) 註冊（可以直接用 GitHub 或 Google 帳號）。
2. **Create project**：

   | 欄位 | 值 |
   |---|---|
   | Project name | `escape-day` |
   | Postgres version | 預設 |
   | Region | **AWS Asia Pacific (Singapore)** |

   ★ 區域一定要選新加坡，跟 Part E 的 Render 同一區。後端每個請求都重新連一次資料庫，跨區時光是建立連線就要一秒以上。

3. 專案首頁按 **Connect**，把 **Connection pooling** 關掉，再複製連線字串。主機名稱裡**不能**有 `-pooler`。這串就是 `DATABASE_URL`，Part E 會用到。
   ★ 後端每次請求自己開、自己關連線，不需要 Neon 的連線池；而且後端啟動時要建表，建表要用直連。
4. 不用手動建表：後端第一次連上資料庫時會自動建好。

免費方案的重點（2026-12 查的，以 [Neon 官網](https://neon.com/docs/introduction/plans) 為準）：每個專案每月 100 CU-hours 的運算、1 GB 儲存空間，閒置 5 分鐘自動休眠，休眠後的第一個請求會慢一點。後端的保活只打 `/api/health`，刻意不碰資料庫，所以 Neon 平常會休眠，不會白白用掉運算時數。

#### Part C. Google 登入（OAuth 用戶端）

要建兩個用戶端：**正式用**（給部署好的網站）與**本機測試用**（給 localhost）。

1. 到 [Google Cloud console](https://console.cloud.google.com) 建一個專案，例如 `escape-day`。Part D 的 Google 地圖也用同一個專案。
2. 左上選單 → **Google Auth Platform**。第一次進去要按 **Get started** 填基本資料：
   - App name：`密室一日遊`；User support email：你的信箱
   - Audience：**External**
   - Contact information：你的信箱
3. **Audience** 頁：發布狀態可以留在 **Testing**，但要把每個會登入的 Google 帳號加進 **Test users**（上限 100 人）；或按 **Publish app** 改成 In production。這個網站只拿基本的登入資料（email、名字），發布不需要 Google 審核。真正決定誰能用的是後端的 `ALLOWED_EMAILS`。
4. **Clients → Create client**，Application type 選 **Web application**，建兩個：

   **正式用**

   | 欄位 | 值 |
   |---|---|
   | Name | `escape-day 正式` |
   | Authorized JavaScript origins | `<前端網址>`（Part F 做完才知道，可以先建，Part G 再回來補） |
   | Authorized redirect URIs | 不用填 |

   **本機測試用**

   | 欄位 | 值 |
   |---|---|
   | Name | `escape-day 本機` |
   | Authorized JavaScript origins | `http://localhost` 和 `http://localhost:5173`（兩個都要加） |

5. 記下兩個 Client ID（長得像 `1234567890-xxxx.apps.googleusercontent.com`）。正式用的填到 Render 的 `GOOGLE_CLIENT_ID` 與 index.html；本機用的填到後端的 `.env`，用法見 escape-day-web README 的 Part A。

★ 網址要一字不差：`https://`、不帶路徑、結尾沒有斜線。對不上時，Google 登入按鈕會說這個 origin 不允許。
★ Client ID 不是祕密（會出現在網頁原始碼裡），也不需要 Client secret：網站只用 Google 給的 ID token 確認你是誰。

#### Part D. Google Maps Platform（金鑰、Map ID、配額、預算）

這一步要綁信用卡。路線、評論、沿路美食、住宿、地圖都靠它。還沒做這一步時，登入、密室資料、存行程照樣能用，用到 Google 的地方會顯示「後端還沒設定 Google 地圖」。

1. **帳單**：Google Cloud console → **Billing** → 把帳單帳戶連到 `escape-day` 專案（信用卡要你自己輸入）。
2. **啟用 API**：APIs & Services → **Library**，啟用這三個：
   - **Places API (New)**（是 New 的那一個，不是舊版的 Places API）
   - **Routes API**
   - **Maps JavaScript API**

   ★ Google 在開通過程中可能會自動建一把沒有限制的金鑰。用不到就刪掉，不然就照下面的方式加上限制。
3. **伺服器金鑰**（給後端）：APIs & Services → **Credentials** → Create credentials → API key，建好後編輯它：

   | 欄位 | 值 |
   |---|---|
   | Name | `escape-day server` |
   | Application restrictions | None |
   | API restrictions | Restrict key：只勾 Places API (New)、Routes API |

   這把就是 Render 的 `GOOGLE_MAPS_SERVER_KEY`。
   ★ 這把只能放在 Render 的環境變數與本機的 `.env`，絕對不能放進 index.html，也不能 commit。
   ★ Render 免費方案沒有固定的對外 IP，所以不設 IP 限制。保護它的是「只能用這兩個 API」，加上第 6 步的配額。
4. **瀏覽器金鑰**（給前端的地圖）：再建一把：

   | 欄位 | 值 |
   |---|---|
   | Name | `escape-day browser` |
   | Application restrictions | Websites：`<前端網址>/*`；要在本機看地圖的話，再加 `http://localhost:5173/*` |
   | API restrictions | Restrict key：只勾 Maps JavaScript API |

   這把填到 index.html 的 `__GOOGLE_MAPS_KEY__`。
   ★ 網站限制不要寫到某一個路徑：前端的 `_headers` 設了 `Referrer-Policy: strict-origin-when-cross-origin`，瀏覽器送給 Google 的只有網域，沒有路徑。
5. **Map ID**（建議做）：Google Maps Platform → **Map management** → **Create map ID**，名稱 `escape-day`，Map type 選 **JavaScript**（Vector 或 Raster 都可以）→ Save。填到 index.html 的 `__GOOGLE_MAP_ID__`。沒填時用 Google 給的示範 ID（`DEMO_MAP_ID`），一樣能顯示。
6. **每日配額（真正的上限）**：Google Maps Platform → **Quotas**，選 API，找名稱裡有 **per day** 的配額，按 Edit 調低。用完之後，當天剩下的請求都會失敗，太平洋時間午夜重算。建議的起始值，之後看用量再調：

   | API | 每日上限 | 大約夠做什麼 |
   |---|---|---|
   | Places API (New) | 300 | 第一次掃描全台工作室最多約 320 次（會分兩天做完）；平常每天約 10 次規劃，再加上看評論 |
   | Routes API | 300 | 每天約 14 次規劃（三段路約 21 次） |
   | Maps JavaScript API | 200 | 每天 200 次地圖載入 |

   ★ 如果某個 API 在 Quotas 頁只有 per minute 的配額，就把每分鐘調低（例如 60），然後靠第 7 步的預算警示，加上後端的 `DAILY_GOOGLE_CALLS_PER_USER`（每人每天上限，預設 400 次）。
7. **預算警示**：Billing → **Budgets & alerts** → Create budget，範圍選 `escape-day` 專案，金額設你能接受的每月上限，通知門檻設 50%、90%、100%。
   ★ 預算只會寄信，不會停掉服務。真正擋住用量的是第 6 步的配額。帳單資料也可能晚一兩天才出現。

**這個網站怎麼用 Google 的額度**。Google 每個 SKU 每月有一段免費用量：Essentials 10,000 次、Pro 5,000 次、Enterprise 1,000 次（2026-12 查的，以 [Google 的價目表](https://developers.google.com/maps/billing-and-pricing/pricing) 為準）。

| 動作 | Google 的 SKU | 每月免費 |
|---|---|---|
| 每週掃描各縣市的工作室（排程） | Places Text Search Pro | 5,000 |
| 找地點（填出發地、密室的 Google 地點） | Places Text Search Pro | 5,000 |
| 看某縣市的工作室清單（含評分） | Places Text Search Enterprise | 1,000 |
| 看評論、日曆查公休日 | Place Details Enterprise + Atmosphere | 1,000 |
| 規劃：沿路美食、住宿 | Places Text Search Enterprise | 1,000 |
| 規劃：走路、大眾運輸 | Compute Routes Essentials | 10,000 |
| 規劃：開車（依車流） | Compute Routes Pro | 5,000 |
| 規劃：機車、共享機車 | Compute Routes Enterprise | 1,000 |
| 行程地圖 | Dynamic Maps | 10,000 |

一次規劃（三段路）大約呼叫 Google 20 到 35 次。機車路線屬於最貴的 Enterprise：用不到的時候，在「排行程」把機車和共享機車取消勾選，省最多。

#### Part E. Render 後端

1. 到 [render.com](https://render.com) 用 GitHub 帳號註冊，允許 Render 讀取 `escape-day-backend`（可以只授權這一個 repo）。
2. **New → Web Service**，選 `escape-day-backend`：

   | 欄位 | 值 |
   |---|---|
   | Name | `escape-day-api`（網址會是 `https://escape-day-api.onrender.com`） |
   | Language | Python 3 |
   | Branch | `main` |
   | Region | **Singapore** |
   | Root Directory | 空白 |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn app:app --workers 2 --threads 4 --timeout 60` |
   | Instance Type | Free |

3. **Environment Variables**：照 Part H 的表填。值不要加引號。`ALLOWED_ORIGINS` 這時還不知道前端網址，先填 `http://localhost:5173`，Part G 再改。`JOB_TOKEN` 自己產生一串亂數：

   ```powershell
   python -c "import secrets; print(secrets.token_urlsafe(32))"
   ```

4. 按 **Deploy Web Service**。部署成功時，log 的最後會出現 gunicorn 的 `Listening at` 與 `Booting worker`。
5. （可選）Settings → **Health Check Path** 填 `/api/health`。

★ Name 被別人用掉的話，Render 會在網址後面加一段亂碼（例如 `escape-day-api-x1y2.onrender.com`）。那就要照 Part G 改 escape-day-web 的 index.html 與 `_headers`。
★ Python 版本由 repo 裡的 `.python-version`（3.15.2）決定，不用另外設。
★ 設定錯了服務會起不來，log 會寫是哪一個環境變數、該怎麼改。
★ 免費方案閒置 15 分鐘會休眠，之後的第一個請求要等大約一分鐘。Part I 的保活排程就是為了這個。

#### Part F. Cloudflare 前端

1. 到 [dash.cloudflare.com](https://dash.cloudflare.com) 註冊。
2. **Workers & Pages → Create → Import a repository**，連 GitHub、選 `escape-day-web`：

   | 欄位 | 值 |
   |---|---|
   | Project name | `escape-day-web`（網址會是 `https://escape-day-web.<你的子網域>.workers.dev`） |
   | Build command | 空白（沒有 build step） |
   | Deploy command | `npx wrangler deploy` |
   | Path（Advanced settings） | `/` |

3. **Save and Deploy**。完成後記下網址，這就是 `<前端網址>`。

★ Project name 要跟 `wrangler.jsonc` 的 `name` 一樣。改名等於部署出另一個 Worker，舊的不會自己消失，要到 Workers & Pages 手動刪。
★ 這時打開網站會看到登入按鈕，但還不能登入：Part G 接起來之後才行。

#### Part G. 把三邊接起來

| 值 | 從哪裡來 | 填到哪裡 |
|---|---|---|
| `<前端網址>` | Part F | Google 正式用 OAuth 用戶端的 Authorized JavaScript origins；地圖瀏覽器金鑰的網站限制（`<前端網址>/*`）；Render 的 `ALLOWED_ORIGINS` |
| `<後端網址>` | Part E | escape-day-web 的 index.html `__ESCAPE_DAY_API_HOST__`；`_headers` 的 `connect-src` |
| 正式用 Client ID | Part C | Render 的 `GOOGLE_CLIENT_ID`；index.html `__GOOGLE_CLIENT_ID__` |
| 地圖瀏覽器金鑰 | Part D | index.html `__GOOGLE_MAPS_KEY__` |
| Map ID | Part D | index.html `__GOOGLE_MAP_ID__` |
| 地圖伺服器金鑰 | Part D | Render 的 `GOOGLE_MAPS_SERVER_KEY` |
| 連線字串 | Part B | Render 的 `DATABASE_URL` |
| `JOB_TOKEN` | Part E 自己產生 | Render 的 `JOB_TOKEN`；cron-job.org 的 `X-Job-Token` 標頭 |

1. Google Auth Platform → Clients → `escape-day 正式` → Authorized JavaScript origins 加上 `<前端網址>` → Save。
2. Credentials → `escape-day browser` → Websites 加上 `<前端網址>/*` → Save。
3. Render → Environment → `ALLOWED_ORIGINS` 改成 `<前端網址>` → Save。Render 會自動重新部署。
4. 改 `escape-day-web/index.html` 的 `site-config`：

   ```json
   {
     "__ESCAPE_DAY_SITE_NAME__": "密室一日遊",
     "__ESCAPE_DAY_API_HOST__": "<後端網址>",
     "__GOOGLE_CLIENT_ID__": "<正式用 Client ID>",
     "__GOOGLE_MAPS_KEY__": "<地圖瀏覽器金鑰>",
     "__GOOGLE_MAP_ID__": "<Map ID>"
   }
   ```

5. `<後端網址>` 不是 `https://escape-day-api.onrender.com` 的話，`_headers` 裡 `connect-src` 的那個主機也要換掉（`node --test` 會檢查兩邊一致）。
6. commit、push escape-day-web，Cloudflare 會自動重新部署；回到 meta repo 記下子模組的新 commit（見「使用方式」）。

★ Google 的設定改完，有時要等幾分鐘才生效。

#### Part H. 環境變數總覽（Render）

| 變數 | 必填 | 說明 |
|---|---|---|
| `DATABASE_URL` | ✅ | Neon 的直連字串（Part B），主機名稱裡沒有 `-pooler`。換掉之後（例如重設 Neon 密碼），所有人都要重新登入一次 |
| `GOOGLE_CLIENT_ID` | ✅ | 正式用 OAuth 用戶端的 Client ID（Part C） |
| `ALLOWED_ORIGINS` | ✅ | 前端網址，多個用逗號分隔；含 `https://`、不帶路徑、結尾沒有斜線 |
| `ALLOWED_EMAILS` | ✅ | 可以登入的 Google 帳號，逗號分隔 |
| `GOOGLE_MAPS_SERVER_KEY` | ⬜ | 地圖伺服器金鑰（Part D）。沒填時：地點、評論、交通、工作室掃描回 503 並說明，其他功能照常 |
| `JOB_TOKEN` | ⬜ | 排程與部署檢查用的密碼（Part E 產生）。沒填時：`/api/ready` 與排程端點回 503 |
| `SESSION_IDLE_DAYS` | ⬜ | 登入閒置幾天後失效，預設 90 |
| `DAILY_GOOGLE_CALLS_PER_USER` | ⬜ | 每人每天最多呼叫 Google 幾次，預設 400 |
| `DB_MAX_CONCURRENT` | ⬜ | 同時最多幾條資料庫連線，預設 5 |
| `PTT_CACHE_SECONDS` | ⬜ | PTT 搜尋結果的快取秒數，預設 21600（6 小時） |
| `HTTP_TIMEOUT_SECONDS` | ⬜ | 呼叫 Google、PTT 的逾時秒數，預設 10 |
| `LOGIN_RATE_PER_MINUTE` | ⬜ | 每個 IP 每分鐘最多登入幾次，預設 10 |

★ 值不要加引號：Render 會把引號原封不動交給程式，後端會拒絕啟動並說明原因。

#### Part I. 排程（cron-job.org）

| 工作 | URL | 方法 | 排程 | 標頭 |
|---|---|---|---|---|
| 保活 | `<後端網址>/api/health` | GET | 每 10 分鐘 | 不用 |
| 更新工作室清單 | `<後端網址>/api/jobs/refresh-studios` | POST | 每小時 | `X-Job-Token: <JOB_TOKEN>` |

1. 到 [cron-job.org](https://cron-job.org) 註冊。
2. **Cronjobs → Create cronjob**：填 Title、URL，Execution schedule 選上表的間隔。
3. 「更新工作室清單」這一條要到 **Advanced** 分頁：Request method 選 POST，Headers 加 `X-Job-Token`，值填你的 `JOB_TOKEN`。
4. 建好後手動執行一次（Test run），回應應該像：

   ```json
   {"refreshed":[{"county":"taipei","found":40}],"failed":[],"remaining":21}
   ```

★ 每次只掃「超過 7 天沒掃」的縣市，而且只做 20 秒：第一次上線後大約半天會把 22 個縣市掃完，之後每個縣市每週更新一次，大部分整點的呼叫什麼都不用做。
★ Render 免費方案每個工作區每月有 750 小時。一個服務 24 小時醒著，31 天是 744 小時，剛好夠；同一個工作區裡不要再放別的免費服務。

#### Part J. 匯入密室資料

`escape-day-backend/seed/rooms.json` 是從各工作室官網整理的密室主題。部署好之後匯入一次：

```powershell
curl.exe -X POST -H "X-Job-Token: <JOB_TOKEN>" <後端網址>/api/jobs/seed-rooms
```

預期：`{"ok":true,"rooms":<筆數>,"written":<筆數>}`

★ `seed/rooms.json` 更新、Render 重新部署之後，再跑一次就好。網站上有人改過或刪過的主題不會被覆蓋。
★ 哪些縣市收了多少、跳過了哪些工作室（以及原因），寫在 `escape-day-backend/seed/COVERAGE.md`。沒收到的，可以登入後在網站上自己補。

#### Part K. 驗證

1. 後端活著（不碰資料庫）：

   ```powershell
   curl.exe <後端網址>/api/health
   ```

   預期：`{"ok":true}`

2. 後端連得上資料庫、地圖金鑰有設：

   ```powershell
   curl.exe -H "X-Job-Token: <JOB_TOKEN>" <後端網址>/api/ready
   ```

   預期：`{"ok":true,"database":"ok","mapsConfigured":true}`

3. 不該公開的檔案沒有被部署出去：

   ```powershell
   curl.exe -s -o NUL -w "%{http_code}" <前端網址>/README.md
   ```

   預期：`404`

4. 安全標頭有生效：

   ```powershell
   curl.exe -sI <前端網址>/
   ```

   預期：看得到 `Content-Security-Policy:` 那一行。

5. 打開 `<前端網址>`，用白名單上的帳號登入。換一個不在白名單上的帳號，應該看到「不在白名單」的說明。
6. 首頁的縣市有工作室數（要等 Part I 的排程掃過）；點一個縣市 → 某個密室的「看評論」：Google 評論有作者與「Google 地圖」標示，PTT 那一區有心得標題。
   ★ PTT 那一區一直顯示「暫時連不到 PTT」的話，可能是 PTT 擋了 Render 的機房 IP。旁邊的搜尋連結仍然能用。
7. 「排行程」排兩場以上、按「規劃路線」：每段路有分類好的交通方式與「最快」，最上面的地圖有圖示。地圖沒出來的話，打開瀏覽器的開發者工具看 Console：
   - `Refused to load` / `Refused to evaluate`：`_headers` 的 CSP 擋到了 Google 地圖，把被擋的主機告訴維護的人。
   - 頁面顯示「金鑰無效，或沒有允許這個網址使用」：回 Part D 第 4 步檢查網站限制。
8. 逃脫吧的連結：首頁任一縣市卡片上的「重度解謎」連結，打開後確認逃脫吧的篩選真的是「重度解謎」。這個代碼（`tags=3`）是照順序推測的，「中度玩家」（`tags=2`）已確認。不對的話，改 `escape-day-backend/plan_utils/counties.py` 的 `ESCAPE_BAR_DIFFICULTY_TAG`。

#### Part L. 之後要改什麼

- **加人、移除人**：改 Render 的 `ALLOWED_EMAILS`（OAuth 還在 Testing 的話，Part C 的 Test users 也要加）。被拿掉的人，下一個請求就不能用了，不用等登入過期。
- **換前端網址**：Part G 表格裡 `<前端網址>` 的三個地方，加上 `wrangler.jsonc` 的 `name`。
- **換後端網址**：index.html 的 `__ESCAPE_DAY_API_HOST__` 與 `_headers` 的 `connect-src`。
- **金鑰外洩**：Google Cloud → Credentials → 那把金鑰 → Regenerate key（或刪掉重建），再更新 Render 或 index.html。
- **共享機車的服務範圍**：`escape-day-backend/plan_utils/shared_scooter.py`，表是 2026-12-08 整理的，建議每半年對一次各家 App。

---

## English

"Escape Room Day Trip" (密室一日遊): pick highly rated intermediate-to-expert escape rooms anywhere in Taiwan, schedule several in one day, and see — for every leg — how long each of seven transport modes takes, which is fastest, and whether you will make it in time. It also suggests well-known food along the way and somewhere to stay.

This repo is not deployed. It only ties the two subsystems together and holds the full setup guide.

### Subsystems

| Subsystem | What it does | Deployed to |
|---|---|---|
| [escape-day-backend](https://github.com/<your-account>/escape-day-backend) | Flask API: Google sign-in with an allowlist, room data, trips, live calls to Google (places, reviews, routes, food, lodging) and PTT post titles | Render (Singapore) + Neon Postgres (Singapore) |
| [escape-day-web](https://github.com/<your-account>/escape-day-web) | Static frontend: county overview, room lists and reviews, trip planner with a calendar, itinerary with a map | Cloudflare Workers |

How each subsystem is designed, and why, is in the "Project Report" of its own README, along with local development steps.

### Usage

Clone with the submodules:

```powershell
git clone --recurse-submodules https://github.com/<your-account>/escape-day.git
```

Already cloned, but the submodule folders are empty:

```powershell
git submodule update --init
```

★ A freshly cloned submodule sits on a commit (detached HEAD). Switch to the branch before changing code in it:

```powershell
cd escape-day-backend
git switch main
```

After pushing a submodule, record its new commit in the meta repo, or anyone who clones it gets the old version:

```powershell
cd ..
git add escape-day-backend escape-day-web
git commit -m "Update submodules"
git push
```

★ `.gitmodules` uses relative URLs (`../escape-day-backend.git`), so nothing needs changing as long as all three repos live under the same GitHub account. If you rename a repo, update `.gitmodules` too.

### Setup Guide

★ Why the guide lives here: going live touches seven places (GitHub, Neon, Google Cloud, Render, Cloudflare, cron-job.org, and index.html), and each needs URLs or keys from the others. A single subsystem's README cannot show the order. Follow Part A to Part K in order; every value a step needs comes from an earlier step.

★ Only you can do these: sign up for the accounts, add a credit card to Google Cloud, create the keys, and paste them into Render. Secrets go only into Render's environment variables and your local `.env` — never into code, never into a commit. The two values in index.html (the Google Client ID and the Maps *browser* key) are the exception: they are public by design.

★ `<frontend URL>`, `<backend URL>` and `<JOB_TOKEN>` below are placeholders for your own values. URLs always include `https://`, with no path and no trailing slash.

#### Part A. Create the repos and push

1. On GitHub, create three **empty** repos (no README, .gitignore or license): `escape-day`, `escape-day-backend`, `escape-day-web`. Public or private both work: there are no secrets in the code, and Render and Cloudflare can deploy private repos.
2. Push the two subsystems first and the meta repo last. The meta repo points at subsystem commits, so those commits must already be on GitHub:

   ```powershell
   cd escape-day\escape-day-backend
   git remote add origin https://github.com/<your-account>/escape-day-backend.git
   git push -u origin main
   cd ..\escape-day-web
   git remote add origin https://github.com/<your-account>/escape-day-web.git
   git push -u origin main
   cd ..
   git remote add origin https://github.com/<your-account>/escape-day.git
   git push -u origin main
   ```

3. Open `escape-day` on GitHub and click the `escape-day-backend` row; it should take you to that commit of the `escape-day-backend` repo.

#### Part B. Neon database

1. Sign up at [neon.com](https://neon.com) (a GitHub or Google account works).
2. **Create project**:

   | Field | Value |
   |---|---|
   | Project name | `escape-day` |
   | Postgres version | default |
   | Region | **AWS Asia Pacific (Singapore)** |

   ★ The region must be Singapore, the same as Render in Part E. The backend opens a fresh database connection per request; across regions, the handshake alone takes over a second.

3. On the project page, click **Connect**, turn **Connection pooling** off, then copy the connection string. The host name must **not** contain `-pooler`. This is your `DATABASE_URL` for Part E.
   ★ The backend opens and closes its own connection per request, so it does not need Neon's pooler, and creating tables at startup requires a direct connection.
4. No manual table creation: the backend creates everything the first time it connects.

Free plan highlights (checked 2026-12; see [Neon's plans page](https://neon.com/docs/introduction/plans) for current terms): 100 CU-hours of compute per project per month, 1 GB of storage, and automatic suspension after 5 idle minutes (the first request after that is slower). The keep-alive job only calls `/api/health`, which deliberately skips the database, so Neon can sleep and does not burn compute hours.

#### Part C. Google sign-in (OAuth clients)

Create two clients: a **production** one (for the deployed site) and a **local test** one (for localhost).

1. In the [Google Cloud console](https://console.cloud.google.com), create a project, e.g. `escape-day`. Google Maps in Part D uses the same project.
2. Menu → **Google Auth Platform**. The first visit asks you to click **Get started** and fill in:
   - App name: `密室一日遊`; User support email: your email
   - Audience: **External**
   - Contact information: your email
3. On the **Audience** page you can leave the publishing status at **Testing**, but then add every Google account that will sign in under **Test users** (up to 100); or click **Publish app** to go to In production. The site only asks for basic sign-in data (email and name), so publishing needs no Google review. Who can actually use the site is decided by the backend's `ALLOWED_EMAILS`.
4. **Clients → Create client**, Application type **Web application**, twice:

   **Production**

   | Field | Value |
   |---|---|
   | Name | `escape-day production` |
   | Authorized JavaScript origins | `<frontend URL>` (known after Part F; create the client now and come back in Part G) |
   | Authorized redirect URIs | leave empty |

   **Local test**

   | Field | Value |
   |---|---|
   | Name | `escape-day local` |
   | Authorized JavaScript origins | `http://localhost` and `http://localhost:5173` (both are required) |

5. Note both Client IDs (they look like `1234567890-xxxx.apps.googleusercontent.com`). The production one goes into Render's `GOOGLE_CLIENT_ID` and index.html; the local one goes into the backend's `.env` — see Part A of the escape-day-web README for how to use it.

★ Origins must match exactly: `https://`, no path, no trailing slash. On a mismatch, the Google button says the origin is not allowed.
★ A Client ID is not a secret (it is in the page source), and no client secret is needed: the site only uses the ID token Google returns to learn who you are.

#### Part D. Google Maps Platform (keys, Map ID, quotas, budget)

This step needs a credit card. Routes, reviews, food along the way, lodging and the map all depend on it. Until it is done, sign-in, room data and saving trips still work; anything that needs Google says the backend has no Maps key yet.

1. **Billing**: Google Cloud console → **Billing** → link a billing account to the `escape-day` project (you enter the card yourself).
2. **Enable the APIs**: APIs & Services → **Library**, enable these three:
   - **Places API (New)** (the New one, not the legacy Places API)
   - **Routes API**
   - **Maps JavaScript API**

   ★ Google may create an unrestricted key for you during onboarding. Delete it if you do not need it, or restrict it as below.
3. **Server key** (for the backend): APIs & Services → **Credentials** → Create credentials → API key, then edit it:

   | Field | Value |
   |---|---|
   | Name | `escape-day server` |
   | Application restrictions | None |
   | API restrictions | Restrict key: only Places API (New) and Routes API |

   This is Render's `GOOGLE_MAPS_SERVER_KEY`.
   ★ It belongs only in Render's environment variables and your local `.env` — never in index.html, never in a commit.
   ★ Render's free plan has no fixed outbound IP, so there is no IP restriction. What protects this key is the two-API restriction plus the quotas in step 6.
4. **Browser key** (for the frontend map): create another one:

   | Field | Value |
   |---|---|
   | Name | `escape-day browser` |
   | Application restrictions | Websites: `<frontend URL>/*`; add `http://localhost:5173/*` too if you want the map locally |
   | API restrictions | Restrict key: only Maps JavaScript API |

   This goes into index.html as `__GOOGLE_MAPS_KEY__`.
   ★ Do not restrict to a specific path: the frontend's `_headers` sets `Referrer-Policy: strict-origin-when-cross-origin`, so the browser sends Google only the origin, not the path.
5. **Map ID** (recommended): Google Maps Platform → **Map management** → **Create map ID**, name `escape-day`, Map type **JavaScript** (Vector or Raster) → Save. Put it in index.html as `__GOOGLE_MAP_ID__`. Without it the site uses Google's demo ID (`DEMO_MAP_ID`), which also works.
6. **Daily quotas (the real cap)**: Google Maps Platform → **Quotas**, pick an API, find a quota with **per day** in its name, click Edit and lower it. Once it runs out, the rest of that day's requests fail; it resets at midnight Pacific time. Suggested starting values, to adjust once you see real usage:

   | API | Daily cap | Roughly enough for |
   |---|---|---|
   | Places API (New) | 300 | The first nationwide studio scan, up to about 320 calls (it finishes over two days); then about 10 plans a day plus reading reviews |
   | Routes API | 300 | About 14 plans a day (a three-leg day is about 21 calls) |
   | Maps JavaScript API | 200 | 200 map loads a day |

   ★ If an API's Quotas page only has per-minute quotas, lower the per-minute one (e.g. to 60) and rely on step 7's budget alerts plus the backend's `DAILY_GOOGLE_CALLS_PER_USER` (a per-user daily limit, 400 by default).
7. **Budget alerts**: Billing → **Budgets & alerts** → Create budget, scoped to the `escape-day` project, with the monthly amount you are comfortable with and alerts at 50%, 90% and 100%.
   ★ A budget only sends email; it does not stop anything. The quotas in step 6 are what actually cap usage. Billing data can also lag by a day or two.

**How the site spends Google quota.** Each SKU has a monthly free allowance: 10,000 calls for Essentials, 5,000 for Pro, 1,000 for Enterprise (checked 2026-12; see [Google's pricing list](https://developers.google.com/maps/billing-and-pricing/pricing) for current numbers).

| Action | Google SKU | Free per month |
|---|---|---|
| Weekly scan of each county's studios (scheduled) | Places Text Search Pro | 5,000 |
| Place search (start point, a room's Google place) | Places Text Search Pro | 5,000 |
| A county's studio list (with ratings) | Places Text Search Enterprise | 1,000 |
| Reviews, and closed days in the calendar | Place Details Enterprise + Atmosphere | 1,000 |
| Planning: food along the way, lodging | Places Text Search Enterprise | 1,000 |
| Planning: walking, public transport | Compute Routes Essentials | 10,000 |
| Planning: driving (traffic-aware) | Compute Routes Pro | 5,000 |
| Planning: scooter, shared scooter | Compute Routes Enterprise | 1,000 |
| Itinerary map | Dynamic Maps | 10,000 |

One plan (three legs) makes about 20 to 35 Google calls. Scooter routing is the most expensive (Enterprise) tier: when you do not need it, untick scooter and shared scooter in the planner to save the most.

#### Part E. Render backend

1. Sign up at [render.com](https://render.com) with GitHub and let Render read `escape-day-backend` (you can grant access to that repo only).
2. **New → Web Service**, pick `escape-day-backend`:

   | Field | Value |
   |---|---|
   | Name | `escape-day-api` (the URL becomes `https://escape-day-api.onrender.com`) |
   | Language | Python 3 |
   | Branch | `main` |
   | Region | **Singapore** |
   | Root Directory | empty |
   | Build Command | `pip install -r requirements.txt` |
   | Start Command | `gunicorn app:app --workers 2 --threads 4 --timeout 60` |
   | Instance Type | Free |

3. **Environment Variables**: fill them in from the table in Part H, without quotes. You do not know the frontend URL yet, so set `ALLOWED_ORIGINS` to `http://localhost:5173` for now and fix it in Part G. Generate a random `JOB_TOKEN`:

   ```powershell
   python -c "import secrets; print(secrets.token_urlsafe(32))"
   ```

4. Click **Deploy Web Service**. A successful deploy ends with gunicorn's `Listening at` and `Booting worker` lines in the log.
5. (Optional) Settings → **Health Check Path**: `/api/health`.

★ If the name is taken, Render appends a random suffix (e.g. `escape-day-api-x1y2.onrender.com`). Then update index.html and `_headers` in escape-day-web as described in Part G.
★ The Python version comes from the repo's `.python-version` (3.15.2); nothing to set.
★ With a bad setting the service refuses to start, and the log names the environment variable and how to fix it.
★ Free services sleep after 15 idle minutes, and the next request waits about a minute. The keep-alive job in Part I prevents that.

#### Part F. Cloudflare frontend

1. Sign up at [dash.cloudflare.com](https://dash.cloudflare.com).
2. **Workers & Pages → Create → Import a repository**, connect GitHub and pick `escape-day-web`:

   | Field | Value |
   |---|---|
   | Project name | `escape-day-web` (the URL becomes `https://escape-day-web.<your-subdomain>.workers.dev`) |
   | Build command | empty (there is no build step) |
   | Deploy command | `npx wrangler deploy` |
   | Path (Advanced settings) | `/` |

3. **Save and Deploy**. Note the URL when it finishes: that is your `<frontend URL>`.

★ The project name must equal `name` in `wrangler.jsonc`. Renaming deploys a second Worker; the old one stays until you delete it under Workers & Pages.
★ At this point the site shows a sign-in button, but sign-in fails until Part G wires everything together.

#### Part G. Wire the three sides together

| Value | Comes from | Goes into |
|---|---|---|
| `<frontend URL>` | Part F | The production OAuth client's Authorized JavaScript origins; the Maps browser key's website restriction (`<frontend URL>/*`); Render's `ALLOWED_ORIGINS` |
| `<backend URL>` | Part E | escape-day-web index.html `__ESCAPE_DAY_API_HOST__`; `connect-src` in `_headers` |
| Production Client ID | Part C | Render's `GOOGLE_CLIENT_ID`; index.html `__GOOGLE_CLIENT_ID__` |
| Maps browser key | Part D | index.html `__GOOGLE_MAPS_KEY__` |
| Map ID | Part D | index.html `__GOOGLE_MAP_ID__` |
| Maps server key | Part D | Render's `GOOGLE_MAPS_SERVER_KEY` |
| Connection string | Part B | Render's `DATABASE_URL` |
| `JOB_TOKEN` | generated in Part E | Render's `JOB_TOKEN`; the `X-Job-Token` header on cron-job.org |

1. Google Auth Platform → Clients → `escape-day production` → add `<frontend URL>` to Authorized JavaScript origins → Save.
2. Credentials → `escape-day browser` → add `<frontend URL>/*` under Websites → Save.
3. Render → Environment → set `ALLOWED_ORIGINS` to `<frontend URL>` → Save. Render redeploys automatically.
4. Edit the `site-config` block in `escape-day-web/index.html`:

   ```json
   {
     "__ESCAPE_DAY_SITE_NAME__": "密室一日遊",
     "__ESCAPE_DAY_API_HOST__": "<backend URL>",
     "__GOOGLE_CLIENT_ID__": "<production Client ID>",
     "__GOOGLE_MAPS_KEY__": "<Maps browser key>",
     "__GOOGLE_MAP_ID__": "<Map ID>"
   }
   ```

5. If `<backend URL>` is not `https://escape-day-api.onrender.com`, replace that host in `connect-src` in `_headers` too (`node --test` checks the two agree).
6. Commit and push escape-day-web; Cloudflare redeploys automatically. Then record the new submodule commit in the meta repo (see "Usage").

★ Google settings can take a few minutes to take effect.

#### Part H. Environment variables (Render)

| Variable | Required | Notes |
|---|---|---|
| `DATABASE_URL` | ✅ | Neon direct connection string (Part B); no `-pooler` in the host. Changing it (for example after resetting the Neon password) signs everyone out once |
| `GOOGLE_CLIENT_ID` | ✅ | Client ID of the production OAuth client (Part C) |
| `ALLOWED_ORIGINS` | ✅ | Frontend URL(s), comma-separated; with `https://`, no path, no trailing slash |
| `ALLOWED_EMAILS` | ✅ | Google accounts allowed to sign in, comma-separated |
| `GOOGLE_MAPS_SERVER_KEY` | ⬜ | Maps server key (Part D). If unset: places, reviews, routes and the studio scan return 503 with an explanation; everything else works |
| `JOB_TOKEN` | ⬜ | Password for scheduled jobs and the deploy check (generated in Part E). If unset: `/api/ready` and the job endpoints return 503 |
| `SESSION_IDLE_DAYS` | ⬜ | Days of inactivity before a sign-in expires; default 90 |
| `DAILY_GOOGLE_CALLS_PER_USER` | ⬜ | Google calls each person may make per day; default 400 |
| `DB_MAX_CONCURRENT` | ⬜ | Maximum simultaneous database connections; default 5 |
| `PTT_CACHE_SECONDS` | ⬜ | How long PTT search results are cached; default 21600 (6 hours) |
| `HTTP_TIMEOUT_SECONDS` | ⬜ | Timeout for calls to Google and PTT; default 10 |
| `LOGIN_RATE_PER_MINUTE` | ⬜ | Sign-in attempts allowed per IP per minute; default 10 |

★ No quotes around values: Render passes them through verbatim, and the backend refuses to start and says why.

#### Part I. Scheduling (cron-job.org)

| Job | URL | Method | Schedule | Header |
|---|---|---|---|---|
| Keep-alive | `<backend URL>/api/health` | GET | every 10 minutes | none |
| Refresh studio lists | `<backend URL>/api/jobs/refresh-studios` | POST | every hour | `X-Job-Token: <JOB_TOKEN>` |

1. Sign up at [cron-job.org](https://cron-job.org).
2. **Cronjobs → Create cronjob**: fill in the title and URL, and pick the interval from the table under Execution schedule.
3. For "Refresh studio lists", open the **Advanced** tab: Request method POST, and add a header `X-Job-Token` with your `JOB_TOKEN` as the value.
4. Run it once by hand (Test run). The response should look like:

   ```json
   {"refreshed":[{"county":"taipei","found":40}],"failed":[],"remaining":21}
   ```

★ Each run only scans counties not scanned in the last 7 days, and stops after 20 seconds. After going live, all 22 counties are scanned within about half a day; after that each county refreshes weekly, and most hourly calls have nothing to do.
★ Render's free plan gives 750 hours per workspace per month. One service awake around the clock uses 744 hours in a 31-day month — just enough — so keep no other free service in the same workspace.

#### Part J. Import the room data

`escape-day-backend/seed/rooms.json` holds escape-room themes collected from the studios' own websites. Import it once after deploying:

```powershell
curl.exe -X POST -H "X-Job-Token: <JOB_TOKEN>" <backend URL>/api/jobs/seed-rooms
```

Expect: `{"ok":true,"rooms":<count>,"written":<count>}`

★ After `seed/rooms.json` changes and Render redeploys, run it again. Themes someone edited or deleted on the site are not overwritten.
★ `escape-day-backend/seed/COVERAGE.md` lists how many themes each county has, which studios were skipped, and why. Anything missing can be added on the site after signing in.

#### Part K. Verification

1. The backend is up (no database involved):

   ```powershell
   curl.exe <backend URL>/api/health
   ```

   Expect: `{"ok":true}`

2. The backend reaches the database and has a Maps key:

   ```powershell
   curl.exe -H "X-Job-Token: <JOB_TOKEN>" <backend URL>/api/ready
   ```

   Expect: `{"ok":true,"database":"ok","mapsConfigured":true}`

3. Files that should not be public were not deployed:

   ```powershell
   curl.exe -s -o NUL -w "%{http_code}" <frontend URL>/README.md
   ```

   Expect: `404`

4. The security headers are in place:

   ```powershell
   curl.exe -sI <frontend URL>/
   ```

   Expect: a `Content-Security-Policy:` line.

5. Open `<frontend URL>` and sign in with an allowlisted account. With an account that is not on the list, you should see the "not on the allowlist" explanation.
6. The county cards on the home page show studio counts (after the Part I job has run). Open a county → "看評論" on a room: Google reviews show the author and the "Google 地圖" attribution, and the PTT section lists post titles.
   ★ If the PTT section always says it cannot reach PTT, PTT may be blocking Render's data-center IPs. The search link next to it still works.
7. In "排行程", add two or more rooms and click "規劃路線": every leg lists the transport modes by category with the fastest one marked, and the map at the top shows the icons. If the map does not appear, open the browser's developer tools and check the Console:
   - `Refused to load` / `Refused to evaluate`: the CSP in `_headers` blocked Google Maps; report the blocked host to whoever maintains the site.
   - The page says the key is invalid or not allowed for this URL: recheck the website restriction in Part D step 4.
8. The Escape.bar links: open the "重度解謎" link on any county card and confirm Escape.bar's filter really shows "重度解謎". That code (`tags=3`) was inferred from the menu order; "中度玩家" (`tags=2`) is confirmed. If it is wrong, change `ESCAPE_BAR_DIFFICULTY_TAG` in `escape-day-backend/plan_utils/counties.py`.

#### Part L. Changing things later

- **Add or remove people**: edit Render's `ALLOWED_EMAILS` (and the Test users from Part C if the OAuth app is still in Testing). Someone removed is locked out on their next request, without waiting for their sign-in to expire.
- **New frontend URL**: the three places for `<frontend URL>` in Part G, plus `name` in `wrangler.jsonc`.
- **New backend URL**: `__ESCAPE_DAY_API_HOST__` in index.html and `connect-src` in `_headers`.
- **Leaked key**: Google Cloud → Credentials → that key → Regenerate key (or delete and recreate it), then update Render or index.html.
- **Shared-scooter coverage**: `escape-day-backend/plan_utils/shared_scooter.py`. The table was compiled on 2026-12-08; check each operator's app about twice a year.
