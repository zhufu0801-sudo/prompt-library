# AI Made Easy · 提示词库

**简体中文** ｜ [日本語](README.ja.md) ｜ [English](README.en.md)

不知道怎么跟 AI 说清楚时用的网站：选一件事，填几个空，就得到一段可以直接复制给 AI 的话。中文、日文、英文都有。

### 👉 [打开网站](https://prompt-studio-demo.zhufu0801.chatgpt.site/)　不用下载，不用注册

![首页：选择任务、补充要求、核对意思、复制使用](docs/screenshot.png)

## 怎么用

1. 选你要做的事，例如「写点东西」「制作图片或视频」「解决问题」。
2. 按提示补充要求。不确定的可以用它给的推荐词。
3. 核对意思，点复制，粘贴到你平常用的 AI 里（ChatGPT、Claude、DeepSeek 等都可以）。

不习惯小字和复杂页面的人，点右上角的「关怀版」：大字、大按钮，一步一步来。

## 里面有什么

- **57 个方向、239 个任务模板**：编程、图片、视频、办公、文案、论文、学习、翻译、生活等
- **10 个修改任务**：改一张图、改一段视频时，把「哪里要改、哪里不能动」写清楚
- **28 个 Skill 说明包**，可以下载，交给支持 Skill 的 AI 用
- **视频项目工作台**：按集、场景、镜头整理，保持人物和画风前后一致
- **收藏和保存方案**。不登录时存在这个浏览器里，清掉 Cookie 就找不回来，重要的请导出

提示词由规则拼出来，网站自己不调用 AI，也不直接生成图片和视频。线上的网站可能比这里的代码新。

## 在自己电脑上运行

需要 [Node.js](https://nodejs.org/) 22.13 以上和 [pnpm](https://pnpm.io/)。

```sh
git clone https://github.com/zhufu0801-sudo/prompt-library
cd prompt-library
pnpm install
pnpm content:build
pnpm db:local
pnpm dev
```

然后打开窗口里显示的地址，一般是 http://localhost:3000 。

想加模板、改内容、了解数据库和每次更新，看[开发和更新记录](docs/DEVELOPMENT.md)。

## 出了问题

先在 [Issues](https://github.com/zhufu0801-sudo/prompt-library/issues?q=is%3Aissue) 里搜一下有没有一样的；没有就新建一条，写清楚发生了什么、怎么做会出现。

## 许可和来源

自己写的代码和内容用 [MIT](LICENSE)。导入的内容保留各自的许可：[AI Short](https://github.com/rockbenben/ChatGPT-Shortcut)（MIT）、prompts.chat（CC0-1.0），以及 Skill 包里写明的上游许可。
