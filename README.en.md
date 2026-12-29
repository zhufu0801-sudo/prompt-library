# AI Made Easy · Prompt Library

[简体中文](README.md) ｜ [日本語](README.ja.md) ｜ **English**

For when you are not sure how to ask an AI. Pick what you want to do, fill in a few blanks, and get text you can paste straight into your AI. Available in English, Chinese and Japanese.

### 👉 [Open the site](https://prompt-studio-demo.zhufu0801.chatgpt.site/)　No download, no sign-up

![Home page (shown in Chinese; switch language at the top right)](docs/screenshot.png)

## How to use it

1. Choose English at the top right, then pick a task such as writing, making images or video, or solving a problem.
2. Add your requirements. If unsure, use the suggested words.
3. Check the meaning, copy, and paste into the AI you already use (ChatGPT, Claude, DeepSeek and so on).

If small text and busy pages are hard to use, there is also a version with large text and buttons that goes one step at a time (button at the top right).

## What is inside

- **57 areas and 239 task templates**: coding, images, video, office work, copywriting, papers, study, translation, daily life and more
- **10 editing tasks** that spell out what to change in an image or video and what to leave alone
- **28 downloadable Skill instruction packs** for AI tools that support Skills
- **A video project workspace** to organise episodes, scenes and shots and keep characters consistent
- **Favourites and saved plans**. Without signing in they belong to this browser and are lost if you clear cookies, so export what matters

Prompts are assembled by rules. The site does not call an AI and does not generate images or video. The live site may be newer than this repository.

## Run it yourself

You need [Node.js](https://nodejs.org/) 22.13 or later and [pnpm](https://pnpm.io/).

```sh
git clone https://github.com/zhufu0801-sudo/prompt-library
cd prompt-library
pnpm install
pnpm content:build
pnpm db:local
pnpm dev
```

Open the address it prints, usually http://localhost:3000 . Adding templates and the change history are covered in the [development notes](docs/DEVELOPMENT.md) (mostly Chinese).

## Problems?

Search the [Issues](https://github.com/zhufu0801-sudo/prompt-library/issues?q=is%3Aissue) first. If it is not there, open a new one and say what happened and how to reproduce it.

## License

Original code and content: [MIT](LICENSE). Imported material keeps its own license: [AI Short](https://github.com/rockbenben/ChatGPT-Shortcut) (MIT), prompts.chat (CC0-1.0), and the upstream notices inside each Skill pack.
