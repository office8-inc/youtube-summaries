# 📺 世界最大級のゲームRobloxが73時間ダウンした理由

## 📋 動画情報

- **タイトル**: The Biggest Game in the World crashed for 73 hours
- **チャンネル**: Coding with Lewis
- **動画URL**: [https://www.youtube.com/watch?v=lNqw1fSodDg](https://www.youtube.com/watch?v=lNqw1fSodDg)
- **動画ID**: lNqw1fSodDg
- **公開日**: 2026年12月01日 02:21
- **再生回数**: 0 回
- **高評価数**: 0

## 💡 概要

この動画は、大手テック企業の障害を振り返るシリーズの第1回として、Robloxが73時間にわたって停止した事故の原因を解説するショート動画です。  
Robloxは1万8000台超のサーバーを持つ自社データセンターを運用しており、全サービスの所在を教える「電話帳」役のソフトウェア（字幕では「console」）に依存していました。  
このソフトの新機能「streaming」を1つのサービスで有効にしたところ翌日午後から不調が始まり、4時35分にはプレイヤーの半数、最終的には全員が接続できなくなりました。  
原因はstreamingが処理を単一のGoチャネルに流していたことと、下層データベースが空き領域を解放しなかったことの2つで、streamingを全面的に無効化して復旧し、ユーザーデータの損失はなかったと伝えています。  

## ⭐ 重要なポイント

- Robloxは1万8000台超のサーバーを持つ自社データセンターを運用し、サービス同士の所在を教える「電話帳」役のソフトウェア1つに全体が依存していた。  
- そのソフトの新機能streamingを1サービスで有効化した翌日午後から不調が始まり、4時35分にプレイヤーの半数、最終的には全員が落ちた。監視ツールも同じソフトに依存していたため一緒にダウンした。  
- 128コアのマシンへの移行やスナップショットからの復元を試しても直らなかった。  
- 原因1：高負荷時にstreamingが処理を単一のGoチャネルに流しており、コアを増やしても同じレーンを奪い合うだけだった。  
- 原因2：下層のデータベースが空き領域を解放せず、16KB以下の新規データを書くたびに7.8MBの空きページ一覧も書き直していた。streamingを全面的に無効化して復旧し、ユーザーデータの損失はなかった。  

## 📖 詳細内容

### 🎬 導入

The biggest game in the world went down for 73 [music] hours. Roblox. This is how it broke, part one, where we talk about big tech disasters. Roblox has their own data centers with over 18,000 servers and one piece of software [music] called console. It's basically the phone book.

### 📋 背景・概要

It tells every service where every other service lives. So, Roblox turned on a newer console feature called streaming for one more service. But by the next afternoon, console started struggling. And by 4:35, half the players are just completely gone. And then eventually everyone, their internal software to monitor this was also using console.

### ⭐ 主要ポイント

So that went down too. And even after moving to a 128 core machine, still broken. Restoring a snapshot broken. [music] Nothing was working. And there were two problems here that they found out.

### 📝 詳細説明

Under that much load, streaming pushed its work through one single go channel. So more cores just meant more things fighting over the same lane. And the database under console [music] never freed up space. So every time it wrote 16 kilobytes or less of new data, it also rewrote a 7.8 megabyte [music] list of empty pages. So they switched streaming off everywhere and found their breakthrough.

### 💡 実例・デモ

As [music] easy as that. Everyone was back and no user data was lost thankfully. But lots of kids were very angry, I bet. Follow for more tech disasters.

---

<div align="center">

**📝 この記事は自動生成されたものです**

生成日: 2026年12月01日

</div>
