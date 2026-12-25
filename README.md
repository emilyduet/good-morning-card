# 早安圖產生器｜長輩圖自己做：每天一張不撞圖的早安圖

> A generator for Taiwanese-style good-morning cards: nine procedurally drawn 3D scenes (lotus, sunflowers, koi, a sleeping cat…), six lettering styles, automatic lunar date and solar term, export to 3 sizes and share to LINE. No photos, no external fonts, no sign-up. Made by Claude Opus 5.6.

打開就有一張今天的早安圖，日期、星期、農曆、節氣都幫你寫好。按一下換一張，喜歡就存下來，傳到 LINE。9 種會動的 3D 花景、6 種字樣、141 句祝福，也可以自己打字、寫「給媽媽」。

**直接用（手機、電腦都可以，不用下載、不用註冊）：https://emilyduet.github.io/good-morning-card/**

影片：https://youtu.be/3iKrzEV8iuc

![荷花](media/lotus.jpg)

## 怎麼用

1. 打開就有今天的圖。不喜歡就按綠色的「換一張」。
2. 按黃色的「改文字」，選「給媽媽」「給爸爸」，或自己打祝福的話；下面可以換字的樣子。
3. 「更多選擇」裡可以挑花景、換日期（先做好過年的圖也可以）。
4. 按紅色的「存圖分享」，選直式、正方形或橫式，再按「傳給親友」選 LINE，或「存到手機」。
5. 如果沒有分享的按鈕，用手指按住圖不放，選「儲存圖片」。

| 窗台上的貓 | 手機直式 |
|---|---|
| ![窗台上的貓](media/cat.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一個花了 38 分 44 秒，輸出 222,689 個 token，網頁程式 911 行。
- 2026 到 2028 年，1,096 天的農曆和 72 個節氣，跟香港天文台公布的資料一天一天比：全部一樣。
- 9 種花景 × 6 種字樣，54 張全部存出來：最大 443 KB，字超出畫面 0 張，同一個編號重畫 0 張不一樣。
- 拿 Windows 內建的文字辨識當「老人家的眼睛」去讀：1,814 個字讀對 82%。
- 手機和電腦都真的操作過：換 6 次都不一樣、換稱呼、自己打字、存三種尺寸；貼超長的字、空白、網頁程式碼都不會壞。
- 還沒測過：真的手機、真的從 LINE 分享。每支手機內建的字型不同，毛筆字看起來會不一樣。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **瀏覽器內建的農曆，把 2027 年春節說成 2 月 7 日**：Chrome 158 和 Edge 159 都這樣，應該是 2 月 6 日，前後 30 天都差一天。改成自己算新月的時間來校正，1,096 天全部對上香港天文台。
- **毛筆字太細，文字辨識只讀對 75%**：白邊加粗、後面加一層薄霧，變成 82%。筆畫加粗反而更糟，字會糊在一起。
- **貓的腳像四顆毛球**：看截圖才發現，改成有前腿的腳掌。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動示範，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個網頁
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
