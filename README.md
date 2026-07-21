# 日本七天旅遊行程規劃網頁

這個專案是一個可直接部署的靜態網頁，用來規劃日本 7 天自由行。網頁包含每日住宿、地點、交通方式、購物清單、早午晚餐、每小時行程區間與花費，並會自動整理成七天總表。

## 立即開啟連結

### 本機預覽連結

在專案資料夾執行：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

然後用瀏覽器開啟：

```text
http://127.0.0.1:8000/index.html
```

> 注意：這是本機連結，只有你自己的電腦在伺服器執行期間可以打開。

### 公開給 Google 搜尋的連結

Google 只能索引公開網址。請先把此專案部署到 GitHub Pages、Netlify、Vercel 或其他網站空間。部署後你的連結會類似：

```text
https://你的帳號.github.io/japan/
```

或：

```text
https://你的網站名稱.netlify.app/
```

部署完成後，建議到 [Google Search Console](https://search.google.com/search-console/) 新增網站，提交網址或網站地圖，讓 Google 更快收錄。

## 檔案說明

- `index.html`：主要網頁程式碼，已包含 HTML、CSS 與 JavaScript。
- `robots.txt`：允許搜尋引擎爬取網站內容。

## 功能

- 第 1 天到第 7 天行程切換。
- 每天可填日期、住宿名稱 / 地址、當日備註。
- 07:00 到 23:00 每小時行程欄位。
- 可填地點、交通方式、要買的東西、早午晚餐、花費與備註。
- 儲存到瀏覽器 `localStorage`，重新整理後仍保留資料。
- 自動產生七天總表與總花費。
- 可列印或另存 PDF。

## GitHub Pages 部署步驟

1. 將此專案推到 GitHub repository。
2. 到 GitHub repository 的 **Settings**。
3. 選擇 **Pages**。
4. Source 選擇目前分支，資料夾選擇 `/root`。
5. 儲存後等待 GitHub 產生公開網址。
6. 用產生的公開網址到 Google Search Console 提交。
