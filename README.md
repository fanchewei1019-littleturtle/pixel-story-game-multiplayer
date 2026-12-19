# 哲瑋 ♥ 咪嚕 連線小天地（雙人 MVP）

像素故事遊戲的雙人連線最小版本，與單人版平行開發，互不影響。
可選**單人模式**（咪嚕 NPC 陪逛）或**雙人連線**（兩支手機/電腦即時同場景）。

## 架構

- **GitHub Pages** 靜態託管（免費子網域，不需買網域）
- **PeerJS 雲端信令**（`0.peerjs.com`，免費、免帳號）只負責牽線；PeerJS 本體 `peerjs.min.js` 已打包在 repo 內，不依賴 CDN
- **WebRTC 點對點**同步位置 / 愛心 / 聊天，資料不經過伺服器
- 不需 Firebase 帳號、不需後端

> ⚠️ 隱私鐵則：這個 repo 必須是 **public**（GitHub 免費帳號 private repo 不能開 Pages），
> 所以**絕對不能**放私人照片、LINE 紀錄或任何敏感內容。MVP 只用像素小人與場景，不含真實照片。
> 單人版的 private repo（`pixel-story-game`）維持 private，不要改公開、不要混用。

## 部署到 GitHub Pages（一次性）

1. 在 GitHub 新建一個 **public** repo，例：`pixel-story-multiplayer`
   （不要勾選加入 README，避免衝突；或勾了也沒關係，push 時處理）
2. 把本資料夾的 `index.html`、`peerjs.min.js` 和這份 README push 到該 repo 的 `main` 分支
3. 到 repo 的 **Settings → Pages**
   - Source 選 **Deploy from a branch**
   - Branch 選 **main** / **(root)**，按 Save
4. 等約 1 分鐘，頁面上方會出現網址，格式：
   `https://<你的 GitHub 帳號>.github.io/pixel-story-multiplayer/`
5. 把這個網址傳給咪嚕，之後每次更新 push 後 Pages 會自動更新同一網址

之後改版：改 `index.html` → push → 約 1 分鐘後同一網址就是最新版。

## 使用方式

**單人模式**：標題畫面按「單人模式」，哲瑋走動、咪嚕 NPC 在場景裡逛，傳愛心她會回愛心。

**雙人連線**：
1. 哲瑋開網址 →「雙人連線」→「開房間」→ 拿到 6 碼房間碼（可一鍵複製）
2. 把房間碼傳給咪嚕（LINE 傳就好）
3. 咪嚕開同一個網址 →「雙人連線」→ 輸入房間碼 →「加入房間」
4. 連上後兩人在同一個夜空草地場景：走動即時同步、♥ 傳愛心、💬 聊天泡泡

操作：電腦用方向鍵 / WASD；手機用左下方向鍵（可斜走），右下 ♥ 和 💬。

## 已知限制與備案

- **NAT 穿透**：WebRTC 點對點在少數網路環境（嚴格 NAT、公司/校園網路）可能連不上，
  畫面會顯示連不上提示。備案：改用 Firebase Realtime Database（免費版）做中繼同步，
  需要一個 Google 帳號開通 Firebase 專案；或加 TURN 伺服器。先實測兩人平常用手機網路/家裡 Wi-Fi 連不連得上再決定。
- **信令依賴 PeerJS 雲端**：`0.peerjs.com` 是免費公開服務，偶爾可能不穩；
  房間碼只在開房期間有效，關掉頁面房間就消失，要重新開房。
- **房間碼防猜**：6 碼英數（約 8.9 億種組合），且只在開房當下有效；陌生人猜中機率極低，
  但不要把房間碼公開貼在公開場合。
- **同時只能 2 人**：第三人加入會被拒絕（房間已滿直接關閉連線）。
- **沒有存檔**：MVP 不保存進度，重新整理就回標題畫面。
- 後續規劃：把單人版章節/小遊戲慢慢轉成可選單人或雙人（合作釣魚、問答出題、一起收集照片等），
  真實照片若要進雙人版，必須先評估 public repo 曝光風險（例如只放低解析、或改走需登入的託管），不可直接把私人照片 push 上來。

## 本機測試

```bash
cd game-multiplayer
python3 -m http.server 8765
# 開 http://localhost:8765 ，開兩個瀏覽器視窗分別開房/加入
# 開發測試可用本機信令：npx peerjs --port 9000 --path /myapp
# 然後開 http://localhost:8765/?peerhost=127.0.0.1&peerport=9000
```
