# 📺 TypeScriptのコンパイラがGo言語に移行した

## 📋 動画情報

- **タイトル**: TypeScript has SWITCHED to Go Lang 💻 #software #coding #tech #javascript #programming
- **チャンネル**: Coding with Lewis
- **動画URL**: [https://www.youtube.com/watch?v=ltjr4LN04dU](https://www.youtube.com/watch?v=ltjr4LN04dU)
- **動画ID**: ltjr4LN04dU
- **公開日**: 2025年03月13日 02:00
- **再生回数**: 0 回
- **高評価数**: 0

## 💡 概要

TypeScriptのコンパイラが、TypeScript自身で書かれた従来の実装からGo言語へ移植されるというニュースを解説する短編動画です。  
最大の理由はパフォーマンスで、マイクロソフトによれば約10倍の高速化を実現しています。  
投稿者も実際に試し、大規模プロジェクトのコンパイルが1.8秒から0.2秒に短縮されたと報告しています。  
なぜCやRustではなくGoなのかという議論もありましたが、Goの構造やパターンがTypeScriptに近く移植しやすいことが決め手だったと紹介しています。  

## ⭐ 重要なポイント

- TypeScriptコンパイラは従来TypeScript自身で書かれた（ブートストラップされた）コンパイラだったが、Go言語へ移植される。  
- 目的はパフォーマンス。150万行のコードのコンパイルが77秒から7.5秒になり、約10倍高速化した。  
- 投稿者が自分で試した大規模プロジェクトでは、従来のコンパイラで1.8秒かかっていたものがGo版では0.2秒だった。  
- 「なぜCを選ばなかったのか」「なぜRustにしないのか」という議論も起きた。  
- 開発チームは、Goの構造やパターンがTypeScriptによく似ていて移植しやすいことから、Goが最適だと判断した。  

## 📖 詳細内容

### 🎬 導入

typescript is now being written in the go programming language specifically the typescript compiler is being ported over to go from previously typescript yes typescript was a bootstrapped compiler now the biggest reason for doing this is about performance obviously and Microsoft has found a 10x improvement over this so 1.5 million lines of code would originally take 77 seconds and now it's down to 7.5 seconds so a 10 and 1 half increase there and I actually downloaded it to give it a try and so originally this large project would take 1.8 seconds under the typescript compiler and then only 0.2 seconds under the Go version of course because it's programming there was some controversy some people are wondering why Microsoft didn't choose C to be honest is kind of a good point and of course why don't you just switch to rust the team realized that go was the best option because the structures and patterns Ino uh closely resemble typescript making it easier to Port over

---

<div align="center">

**📝 この記事は自動生成されたものです**

生成日: 2026年12月18日

</div>
