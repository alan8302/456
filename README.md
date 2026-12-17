# 墨影閣 — 水墨卡牌傳

一款為 iPhone／iPad 與 Android 設計的 Roguelike 卡牌遊戲原型。

## 已實作

- 5 名角色：劍客、武僧、藥師、弓士、墨士
- 角色專屬牌組，獎勳牌也只會是該角色牌
- 回合制戰鬥、能量、生命、格擋與敵人意圖
- 5 場戰鬥與最終 Boss
- 戰鬥獎勳、生命提升與角色牌組成長
- PWA 安裝與離線快取
- 手機橫直螢幕自適應介面

## iPhone／iPad 上遊玩

1. 啟用 GitHub Pages。
2. 在 Safari 開啟遊戲網址。
3. 點擊「分享」→「加入主畫面」。
4. 從主畫面全螢幕開啟。

## 啟用 GitHub Pages

在倉庫選擇 **Settings → Pages**：

- **Source**：Deploy from a branch
- **Branch**：`main`
- **Folder**：`/(root)`
- 儲存後等待部署完成

遊戲會出現在：`https://alan8302.github.io/456/`

## 本機測試

```bash
python3 -m http.server 8080
```

然後於瀏覽器開啟 `http://localhost:8080`。
