# 📺 手元のLLMを微調整してフロンティアモデルを超える（Nvidia提供・PR）

## 📋 動画情報

- **タイトル**: Fine Tuning a LLM to beat the frontier #ad
- **チャンネル**: Coding with Lewis
- **動画URL**: [https://www.youtube.com/watch?v=SsPGrs73ySY](https://www.youtube.com/watch?v=SsPGrs73ySY)
- **動画ID**: SsPGrs73ySY
- **公開日**: 2026年12月17日 02:53
- **再生回数**: 0 回
- **高評価数**: 0

## 💡 概要

毎週のように新しいAIがランキング首位に立つ一方、動かすにはデータセンターが要るという状況に対し、手元で動くモデルを自分用に鍛える様子を紹介する短い動画です（Nvidiaのスポンサー動画）。  
題材はQwen 3.6 35B A3B。何でもこなすが突出した強みはなく、投稿者の生産性アプリではエージェントが理由もなく不安定になることがあったといいます。  
そこで共有メモリ64GBのRTX Spark上で、自分のアプリの実際の利用場面を使ってファインチューニングを実施しました。  
自作ベンチマークでは、フロンティアモデルの約91%に対して93%を記録。「最良のモデルは最大のモデルではなく、自分のタスクを一番よく知っているモデル」と締めくくっています。

## ⭐ 重要なポイント

- ベースモデルはQwen 3.6 35B A3B。「何でも屋だが、どれも極めてはいない」という評価で、アプリ内のエージェントが突然おかしな動きをするのが課題だった。  
- 学習データは自分のアプリの実際の場面。件数は動画の前半で3,200件、後半では「約4,000件」と説明されている。  
- 学習時に見せていない153件の場面で93%を達成し、約91%だったフロンティアモデルを上回った。いずれも投稿者の自作ベンチマークでの数値。  
- 大きな改善点の一つは、延々と考え続ける挙動を抑えたこと。以前は推論テキストが長すぎて、表示するとページが落ちることもあった。  
- 処理はすべて手元のRTX Spark（共有メモリ64GB）で完結し、クラウドは不使用。ネットを切っても動き続け、常時起動なのでノートPCやスマホからも使える。

## 📖 詳細内容

### 🎬 導入

Every week a new AI is topping the leaderboards, but you need a data center in order to use it. But what if the best one can run on your device locally? This right here is Quen 3.6 35B A3B. It's a mouthful, I know. It's a jack of all trades, but a master of none.

### 📋 背景・概要

So that means for my productivity software, my agent just kind of randomly trips out almost like for no reason. So I'm going to fine tune the model with 3200 real scenarios for my app using the RTX Spark. This video is sponsored by Nvidia. I made a benchmark and the frontier models get about 91%. Uh so that's the score to chase here.

### ⭐ 主要ポイント

I'm running on slop on the RTX Spark, 64 gigs of shared memory, enough to fine tune a 35 billion parameter model on my desk. Now, one of the biggest improvements is stopping Quen from thinking for an eternity. Like sometimes you just click on that reasoning and it crashes the page because of how much text there is. So I fine tuned it on almost 4,000 real situations for my app right here. And on 153 situations, uh it had never seen before, we get 93%, which is beating the frontier models actually.

### 📝 詳細説明

None of it touched the cloud. I could pull the internet and it'd keep going. And it's always on, so I can jump into it from my laptop or my phone. The best model isn't the biggest one, it's just the one that knows your tasks the best. And you can make it yourself on your desk.

### 💡 実例・デモ

Follow for more.

---

<div align="center">

**📝 この記事は自動生成されたものです**

生成日: 2026年12月17日

</div>
