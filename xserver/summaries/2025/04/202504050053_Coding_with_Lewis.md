# 📺 Googleが機能を追加してくれないので、自分で作った

## 📋 動画情報

- **タイトル**: Google Refused to Add this Feature So I Did It Myself
- **チャンネル**: Coding with Lewis
- **動画URL**: [https://www.youtube.com/watch?v=lhjgj45x66Y](https://www.youtube.com/watch?v=lhjgj45x66Y)
- **動画ID**: lhjgj45x66Y
- **公開日**: 2025年04月05日 00:53
- **再生回数**: 0 回
- **高評価数**: 0

## 💡 概要

この動画は、Google Tasksに「ホットキーで呼び出してすぐタスクを書き込む」機能が無いことに不満を持った投稿者が、それを自作するまでの開発記です。  
Go言語の学習も兼ねて、Goのバックエンドとフロントエンドを組み合わせるクロスプラットフォームフレームワークWailsを採用し、ReactとTypeScriptでUIを作っています。  
キー操作で現れる枠なし・透明背景のウィンドウからGoogle Tasks APIにタスクを送り、OpenAIのGPT-4のStructured Outputで日付・説明・短縮タイトル・タグに分解してから登録する仕組みを作りました。  
拡張するうちにカレンダーやメールの連携まで考え始め、「これはRaycastを作り直しているだけでは」と気づくオチで締めくくっています。  

## ⭐ 重要なポイント

- Google Tasksはブラウザからしか操作できず、他のToDoアプリが標準で持つ「ホットキー＋ポップアップで即入力」機能が無い。要望している人も見当たらないため自作することにした。  
- フレームワークはWails（Goバックエンド＋JavaScriptフロントエンド）。ElectronはアプリごとにChromiumを同梱するのに対し、WailsやTauriはOSのネイティブブラウザを使うため余計なものを同梱しない点を選定理由に挙げている。  
- Goを選んだ理由は明示的なエラーハンドリングと型システム。一方で、JSONのシリアライズに必要なstruct tagは書くのも見るのも嫌いだと不満も述べている。  
- Google TasksのAPIでは多数のプロパティのうちtitle・due・notesを使用。入力テキストをタイトルに入れ、期日は当日に設定する。前処理としてGPT-4のStructured Outputで入力を日付・説明・短縮タイトル・タグに分解する。  
- 設定タブ、フェードインのアニメーション、キーボードショートカットなどを追加。カレンダーやメールの連携まで広げたところで「Raycastを作り直していた」と気づき、Microsoftも同様のものを出していたと知るオチがつく。本動画はGoLand（JetBrains）のスポンサー回。  

## 📖 詳細内容

### 🎬 導入

I wanted this simple feature in Google Tasks, but it didn't exist. And by the looks of it, it wasn't ever going to exist. So I'm going to build it myself as all programmers do. Google Calendar, it's a staple for anyone. Right?

### 📋 背景・概要

It's kind of the calendar application. I use Google Calendar a lot, and I actually wanted to try out the new Google Tasks, since it integrates integrates perfectly into Google Calendar. So yeah. Okay. Cool.

### ⭐ 主要ポイント

If you've seen my other videos, I have one important rule with productivity. When I think of something that needs to get done, write it down fast. So a hotkey, can just press like that, and a pop up that comes up with that, I can just type something in, hit enter, and then let it do the job for me, you know, in out. That's perfect. I want that for basically all my applications.

### 📝 詳細説明

And if you look at any other to do app or whatever, they have this functionality basically from the get go. Like, it's almost like, you know, priority number one. But Google Tasks doesn't seem to want to do that. And it only allows you to interact with the application through your browser, which I wanna get rid of my tabs. I don't wanna add a new one.

### 💡 実例・デモ

And nowhere online do I see anything or anyone suggesting this feature. So good luck trying to send in a Google forum request. Like, that's not gonna happen. So screw it. We're building it ourselves.

### 🔧 技術的詳細

So here's what we're gonna build. A window that can pop up on Keypress. This will allow you to type something in and let you know what was sent when hitting enter. Process the request in between Google and our app that can use natural language processing to automatically tag and do other fun stuff. Save to Google and possibly have a couple of other fun features that can maybe show me the lists or give me a summary, whatever.

### 🎯 応用例

Okay. Let's go. Oh, and let's kill two birds with one stone. Okay? I'm trying to learn the Go programming language, ironically from Google, and I want to build a desktop app that you can run from anywhere.

### 💭 考察

So why don't we give that a try as well? I'm going to use Whales, which is a cross platform application framework that uses Go in the back end and JavaScript in the front end. And this is similar to Tori, which uses Rust on the back end instead of Go and then JavaScript on the front end. It has the same philosophy as Electron, which runs JavaScript on the back end and the front end, but the issue with this is that it has to install a new version of Chromium web browser in each installation. So if you have five apps, you have five versions of Chrome being downloaded.

### 📌 まとめ

No. Now if you have experience or are brand new to the Go programming language, then you have to give GoLand a try, is the sponsor of today's video. If you've seen my videos, you know how often I use JetBrains IDEs to make my stupid ideas a reality. I don't know why they keep sponsoring, the channel. Just like all JetBrains IDEs, Goland has built in version control, database features, and an advanced AI assistant.

### ✅ 結論

But what makes Goland great for co developers is the debugger, which can save you a ton of hassle by letting you do a live expression in the console and get better insights on why your code isn't working. And also for a newcomer like me, the small features like the automatic key insert, or navigating code blocks and adding keys to tags, which you'll see why this is a lifesaver later on in this video. Foreshadowing, I guess. If you want to learn Go or become a better Go developer, then check out GoLand by JetBrains. Thanks JetBrains again for sponsoring this channel.

### 📚 追加情報

I love you. Something like Whales and Rust, they use your operating system's natural browser. Natural browser. I I'm not reading that off of a script. I just made that up.

### 🔖 補足

And because it uses your OS's native browser, it doesn't have to package anything, but you still get the advantage of building a web app. So let's open up GoLand. You're probably asking why Go? Well, my software breaks a lot as you've seen in all my other videos. And I like the explicit air handling so that I can just prep for it better and create better user experience.

### 🎨 セクション 13

Also, like the type system that Go has as well. I'm also just going to be honest. I want to feel cool. Okay? I can't flex as a TypeScript or Python developer.

### 🚀 セクション 14

Right? If anything, I'm at the bottom of the the list. I love working with the web. So using React and TypeScript is going to make, this app look really professional. I'm really excited to do it.

### ⚡ セクション 15

So here's what I got off my first little hop here. I'm able to get, like, a borderless window with a transparent background, and just adding a little calculator app into this. I can do that, with just a key button right here. So click right there. Cool.

### 🌟 セクション 16

And then if I type in, just like a mathematical equation, it does it for me. Thank you. Like, comment, and subscribe if you want more. And it's actually surprisingly easy to set up with Whales. So pro tip for all you Go developers, as an ex Google tech lead, ex millionaire, if you click this cute little gopher in Go land, he will provide all the attributes for you.

### 🎬 セクション 17

Thank you, my dude. So the way Whales works is that it brings all the functions that you wanna do on startup. So if I wanted to do, like, a search service, I would have to define it here as well as the calculator service right here. For the sake of a demo, I'm just going to include the calculator app that I start off with, But I think we can add endpoints to our services as well. Let's just finish off this feature with a bang.

### 📋 セクション 18

I'm going to have a toggle visibility button. I'll hard code the button I want for now. Eventually, I kinda wanna add, like, a setting screen because it's just gonna live as a service on your, like, Windows pop up or Mac or Linux. I mean, whatever you use. Now, I can cosplay as a Mac user.

### ⭐ セクション 19

It's like Spotlight. Now, let's swap for a second here. Let's connect to some Google APIs, before we do some processing in the middle. I wanna see if we can just get it raw on the other side. Okay?

### 📝 セクション 20

Weird word choice, by the way. Sorry. So the good news is is that we can just use Google's API client they provide you for Go, you know, the programming language that they made. Bad news though, it's Google APIs. And they are scary, scary to use.

### 💡 セクション 21

I will pretend that this is Google's attempt at discouraging me. I was able to solve your silly little g cloud console and OWA setup thanks to my incredible programming skills as a 10 x engineer. Okay? You think you can outsmart me? Think again.

### 🔧 セクション 22

This isn't my first rodeo. Anyway, here's the code for doing that. I I forgot to take my pills this morning. Now, Goland, show me the task type. Now you can see here that this task type has a lot of different properties that we have to add into it, like assignment info, completed, deleted, due, etcetera.

### 🎯 セクション 23

But the fields that I care about the most are title, due, and notes. This should be pretty easy to set up with what I have. As soon as I hit the enter button, we'll take the text from the text box and put it into the title attribute, then due will automatically set to today until the next section. Notes, I think, is important, but we'll need to find another way to add this in. Maybe in the next section.

### 💭 セクション 24

Now let's just go ahead and give this a test. So when I run this, it runs pretty snappy. You know, I just hit enter on the keyboard or whatever thing you wanna do, and it just kind of disappears. I definitely need to add some sort of, like, loading or something that says, like, you know, it was sent maybe in the background, but it's very snappy. One last little feature though.

### 📌 セクション 25

I'm sorry. I have to do it. AI. I know. I know you guys hate AI.

### ✅ セクション 26

Okay? But, I mean, it's taking your job. It's taking mine, so I might as well just, embrace it. So let's just do a function call with OpenAI's GPT four to populate the required fields if needed. So a little preprocessing set, but I think it adds a lot, especially when you wanna start sorting things.

### 📚 セクション 27

If you checked out my video that I did with Python where I rebuilt, like, an $800 app, the preprocessing or postprocessing method, and that has been a huge help in taking a transcription and making it just really simple. We could probably add something similar to this as well. I use the structured output method in the OpenAI API. This way, I can guarantee a certain JSON object back. I define my system prompt to basically say, parse the string into certain categories, And these categories being date, description, short version of the task, and tags.

### 🔖 セクション 28

Now here's a little gripe I have about the Go programming language, specifically struct tags. We know what a struct is, this little object definition. But in order to use this with JSON and have it serialized to a certain key and validated, you have to add a struct tag. And that's what this looks like. Now, personally, I hate writing it and I hate looking at it too.

### 🎨 セクション 29

But anyway, when I run it, I get the structured output that I'm looking for. Awesome. Then I just pass this back into the API from what we did normally and we get something that works. So something I realized when building this is that I love the whole idea of just pressing something on your keyboard, typing it in, and then forgetting about it just to come to it later at some point. So I realized that there's a lot of great things I can do with this user interface.

### 🚀 セクション 30

In fact, we use so many softwares every single day. Why not just build a software that can just, you know, automate a lot of these tools for you? In fact, I can get my calendar events or my latest emails this way too. Maybe I can add some features, maybe add an easy way for people to plug in their own applications to this. I'll create a little library that people can just fill in the blanks and put it in.

### ⚡ セクション 31

And so far, this is becoming actually insane. I'm creating a lot of integrations here that just really make sense at wait a minute. Wait a damn minute. Did I just recreate Raycast? I could have raised $50,000,000.

### 🌟 セクション 32

And literally three days before this video goes live, I find out that Microsoft also made their own version. What am I doing with my life? So let's move things out a little bit. I added a settings tab so you can change some of the items that would require hard coded attributes like API keys, etcetera, which I don't do. I don't I don't hard code API keys into my code.

### 🎬 セクション 33

Yeah. I do. I wanted to add some animation to this to make it feel snappy, but also somewhat professional. I like this fade in up that I do. I also like the new items coming down as well when you start typing.

### 📋 セクション 34

It just adds a little bit more to the interface. I started working on this feature that let me put in keyboard shortcuts for certain actions. That way, don't have to type. It'll just automatically work. There's a lot of things that I can do with this application.

### ⭐ セクション 35

And because I'm using Go, it feels like I can make some really secure code that won't break or at least break, and I know it did. Unlike my other projects, I just break kind of just by me looking at it. Make sure to check out Goland if you want to learn Go or if you want to improve your Go productivity. Thanks for watching. Peace out, coders.

---

<div align="center">

**📝 この記事は自動生成されたものです**

生成日: 2026年12月03日

</div>
