# AI Made Easy · プロンプト集

[简体中文](README.md) ｜ **日本語** ｜ [English](README.en.md)

AI への頼み方が分からないときに使うサイトです。やりたいことを選び、いくつか記入すると、そのまま AI に貼り付けられる文章ができます。日本語、中国語、英語に対応しています。

### 👉 [サイトを開く](https://prompt-studio-demo.zhufu0801.chatgpt.site/)　ダウンロードも登録も不要です

![トップページ（中国語表示。右上で日本語に切り替えられます）](docs/screenshot.png)

## 使い方

1. 右上で日本語を選び、「文章を書く」「画像や動画を作る」など、やりたいことを選びます。
2. 案内に沿って条件を足します。迷ったら、候補の言葉を選べます。
3. 内容を確かめてコピーし、ふだん使っている AI（ChatGPT、Claude、DeepSeek など）に貼り付けます。

小さな文字や複雑な画面が苦手な方のために、大きな文字とボタンで一つずつ進む画面もあります（右上のボタンから）。

## 入っているもの

- **57 分野、239 の作業テンプレート**：プログラミング、画像、動画、事務、文章、論文、学習、翻訳、生活など
- **画像と動画を直すための 10 の作業**：直す所と変えない所をはっきり伝えます
- **28 の Skill 説明パック**：ダウンロードして、Skill に対応した AI で使えます
- **動画プロジェクト**：話、場面、カットごとに整理し、人物や画風をそろえます
- **お気に入りと保存**：ログインしないときはこのブラウザーに結び付きます。Cookie を消すと戻せないので、大切なものは書き出してください

文章は決まった規則で組み立てます。サイト自体は AI を呼び出さず、画像や動画も作りません。公開中のサイトは、このリポジトリより新しいことがあります。

## 自分のパソコンで動かす

[Node.js](https://nodejs.org/) 22.13 以上と [pnpm](https://pnpm.io/) が必要です。

```sh
git clone https://github.com/zhufu0801-sudo/prompt-library
cd prompt-library
pnpm install
pnpm content:build
pnpm db:local
pnpm dev
```

画面に表示されたアドレスを開きます（通常は http://localhost:3000 ）。テンプレートの追加方法と更新の記録は [開発メモ](docs/DEVELOPMENT.md)（中国語）にあります。

## 困ったとき

まず [Issues](https://github.com/zhufu0801-sudo/prompt-library/issues?q=is%3Aissue) で同じ報告がないか探し、なければ新しく作って、起きたことと再現手順を書いてください。

## ライセンス

自作のコードと内容は [MIT](LICENSE) です。取り込んだ内容は元のライセンスに従います：[AI Short](https://github.com/rockbenben/ChatGPT-Shortcut)（MIT）、prompts.chat（CC0-1.0）、各 Skill パックに記載のもの。
