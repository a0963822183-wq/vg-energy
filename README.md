# VG 能量計數器：安裝成 App

這個資料夾是一個 PWA（可安裝的網頁 App）。放上 GitHub Pages 之後，你會有一個自己的網址，手機和平板都能「安裝」到主畫面，打開是全螢幕，沒有網路也能用。

## 一、放上 GitHub Pages（免費，約 5 分鐘）

1. 到 https://github.com 註冊或登入。
2. 右上角「+」→「New repository」，名稱填 `vg-energy`，選「Public」，按「Create repository」。
3. 在新的 repository 頁面點「uploading an existing file」，把這個資料夾裡的所有東西（`index.html`、`manifest.webmanifest`、`sw.js`、整個 `icons` 資料夾）拖進去，按「Commit changes」。
4. 到「Settings」→ 左側「Pages」→「Branch」選 `main`、資料夾選 `/ (root)`，按「Save」。
5. 等一到兩分鐘，頁面上方會出現網址，例如：`https://你的帳號.github.io/vg-energy/`

## 二、安裝到手機或平板

**iPhone／iPad（Safari）**
用 Safari 打開上面的網址，點「分享」→「加入主畫面」→「新增」。

**Android 手機／平板（Chrome）**
用 Chrome 打開網址，點網址列的「安裝」圖示，或「⋮」→「安裝應用程式」。

安裝後第一次打開需要有網路，之後就可以離線使用。

## 三、之後要更新

把新的 `index.html` 上傳覆蓋，並把 `sw.js` 第一行的 `vg-energy-v1` 改成 `vg-energy-v2`（每次更新都加 1），App 下次打開時就會換成新版。
