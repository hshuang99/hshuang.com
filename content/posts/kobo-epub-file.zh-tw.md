---
title: "Kobo 與迷彩"
date: 2026-12-09T16:50:00+08:00
lastmod: 2026-12-09T19:24:00+08:00
author: "黃宏勝"
categories:
  - 科技
tags:
  - 成功嶺
  - kobo
  - kobo-book-downloader
  - 電子書
  - EPUB
  - calibre
  - Linux
summary: "血濺車籠埔，淚灑關東橋，魂斷金六結，亡命成功嶺，地獄在龍泉，新中是樂園，歡樂滿仁武，官田渡假村，快樂斗煥坪，歡樂衛武營，大內是高手"
description: "血濺車籠埔，淚灑關東橋，魂斷金六結，亡命成功嶺，地獄在龍泉，新中是樂園，歡樂滿仁武，官田渡假村，快樂斗煥坪，歡樂衛武營，大內是高手"
featureimage: ""
slug: "kobo-epub-file"
---
由於下週要進去成功嶺蹲了，所以我要開始準備把一些買過的書影印出來帶進去，因為這 20 天除了一直上課之外大概都閒的要命；除了把大腦留在營外，最重要的就是要帶點東西進去看。而內政部規定成冊的書算是違禁品，所以我打算列印電子檔，這算是電子書其中一個好處吧。

我基本上都在 Kobo 平台買書，不過官方出的桌面版只能在 Windows 跟 MacOS 上安裝且下載書檔，卻不支援 Linux。哭阿，Kobo 的封閉式閱讀器應該都是 Linux 魔改的，怎麼可能沒工程師會做 Linux 版的 Image 呢？[^1]

幸好這時代就是這麼方便，github 上有開源的命令列工具可以幫助我們：[kobo-book-downloader](https://github.com/TnS-hun/kobo-book-downloader)

## kobo-book-downloader

首先要確保電腦有裝 Python 3.x 版本，可以用下列指令驗證看看

```bash
python --version
```
如果有的話就可以直接 clone 該 github 專案到你目前的目錄底下
```bash
git clone https://github.com/TnS-hun/kobo-book-downloader.git
```
進入該資料夾後，python 基本上都會用 requirement.txt 來讓使用者安裝所有需要的套件，執行：
```bash
pip install -r requirements.txt
```
然後可以試著把所有買過的書都列出來，在第一次嘗試時會跟 Kobo 閱讀器一樣透過官方的網頁進行登入動作
```bash
python kobo-book-downloader list --all
```

![kobo-id](https://media.secologies.com/kobo-id.webp)

當下載器回傳所有書籍後，前面會顯示一組 ID，可以利用該 ID 進行下載 EPUB 書檔。使用者可以選擇下載的書檔是否要取名，抑或是直接使用官方的名字
```bash
python kobo-book-downloader get /欲放置的路徑/ 01234567-89ab-cdef-0123-456789abcdef
```
我個人都傾向不自己取名，都直接用原本的書名啦

![kobo-epub-download](https://media.secologies.com/kobo-epub-download.webp)

這樣就能在我的 Linux 機器上取得 Kobo 的 EPUB 書檔啦

## calibre
接著我通常會把下載的書籍放在 [calibre 電子書管理器](https://calibre-ebook.com/)裡頭，這是在多平台上皆有開源且免費的管理器，包括 Linux。我需要使用它是因為我想要把 EPUB 檔轉成 PDF 格式。

只需要把 EPUB 書檔新增進去出現在書單內，在針對該書按右鍵就有一鍵轉換了，非常方便。

![calibre-convert](https://media.secologies.com/calibre-convert.webp)

輸出選 PDF 就行，最後會把所有東西都匯出來，我就有 PDF 檔可以列印了

![calibre-export](https://media.secologies.com/calibre-export.webp)

[^1]: Rakuten Kobo Inc. "在 PC 或 Mac 上安裝 Kobo Desktop," [https://help.kobo.com/hc/zh-tw/articles/360020121953-%E5%9C%A8-PC-%E6%88%96-Mac-%E4%B8%8A%E5%AE%89%E8%A3%9D-Kobo-Desktop](https://help.kobo.com/hc/zh-tw/articles/360020121953-%E5%9C%A8-PC-%E6%88%96-Mac-%E4%B8%8A%E5%AE%89%E8%A3%9D-Kobo-Desktop)
