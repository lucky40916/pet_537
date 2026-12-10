# 烏薩奇・桌面寵物

《吉伊卡哇》的兩隻同人動畫寵物，為 ChatGPT／Codex 桌面版製作。

[下載安裝包](https://github.com/lucky40916/pet/blob/main/chiikawa-usagi-pets.zip)

![趴趴（左）和翻滾（右）的並排動畫](usagi-duo.gif)

預覽顯示安裝包內建的動作。要讓翻滾版在等待回覆時轉手手，可以在安裝前依照下方步驟套用。

| 寵物 | 動作特色 |
| --- | --- |
| **烏薩奇・趴趴** | 趴著抬耳偷看、貼地跑、揮手、整團跳起。 |
| **烏薩奇・翻滾** | 待機吹泡泡、戴花冠喊「呀哈」、前空翻、露屁屁和舉放大鏡。 |

兩隻都用 v2 動畫圖集。每套有 9 種動畫及 16 個視線方向。

## 在 Windows 安裝

1. 開啟上方的安裝包連結，按 **Download raw file** 下載 ZIP，然後解壓縮。
2. 將 `pets` 裡的 `usagi-flop` 和 `usagi-roll` 資料夾複製到 `%USERPROFILE%\.codex\pets\`。每個資料夾都要保留 `pet.json` 和 `spritesheet.webp`。
3. 打開 ChatGPT 桌面版的 **設定 → 寵物**，按 **重新整理**，再選擇想用的寵物。要顯示浮動寵物，可以在聊天輸入 `/pet`。

[ChatGPT 桌面寵物說明](https://learn.chatgpt.com/docs/pets)

## 翻滾版的轉手手動作

安裝包內建一組可離線使用的等待動作。要套用和分享者使用的翻滾版相同的轉手手動作，請在解壓縮後的資料夾開啟 PowerShell，用 Python 3 執行以下指令，再把 `pets/usagi-roll` 複製到安裝位置。

```powershell
py -m pip install Pillow
py restore_petdex_waiting.py
```

腳本會從 Petdex 下載瑞的原始圖格，套用原版的播放順序及尺寸調整。若來源暫時無法取得，仍可使用解壓縮後的寵物。

## 作品來源

- 烏薩奇角色出自ナガノ的《ちいかわ》。本專案為粉絲製作。[電視動畫官網](https://www.anime-chiikawa.jp/)
- 翻滾版「檢查成果」的讀紙與放大鏡動作參考 Spencer 的 Usagi，圖格重新繪製。[Spencer 原作](https://www.aimcp.info/en/codex-pets/usagi-ec6f635e)
- 翻滾版「等待回覆」的轉手手圖格由 Petdex 創作者瑞繪製，可用上方的腳本向 Petdex 取得。[Petdex 原作](https://petdex.dev/pets/usagi-9)
