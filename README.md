# 🎄 Kids Diana Show - 圣诞送礼大冒险（Santa Delivers Christmas Gifts）

一个为 5 岁小朋友打造的温暖、欢快、**零构建（Zero-Build）单文件**中英双语互动学习网页，可直接部署到 **GitHub Pages**，适配 iPad / Mac / 桌面浏览器触控操作。

## ✨ 功能模块

### 1. 🎬 看视频学英语（Watch & Learn）
- 内嵌 YouTube 原视频：`https://www.youtube.com/embed/02ltL9fornU`
- 点击 4 个大号场景按钮即可平滑跳转到对应时间戳，并高亮同步显示该场景的重点句子跟读卡：
  1. **选座驾**（Choose a Transport `00:00`）
  2. **大卡车送礼**（The Truck Delivery `01:15`）
  3. **摩托与敞篷车**（Bike & Convertible `02:25`）
  4. **回归雪橇**（Back to Sleigh `05:30`）

### 2. 🃏 双语点读卡（IPA 音标 + 带声调拼音）
- 英文上方显示国际音标（IPA），中文上方显示带声调拼音（核心单词采用 `<ruby>` 对齐）。
- 点击整张卡片自动**先读英文、再读中文**；也可单独点击 **EN** / **中** 按钮跟读。
- 完整收录 **10 个核心单词**（Santa, Reindeer, Present, Sleigh, Truck, Bike, Ice, Doll, Driver, Officer）与 **12 句圣诞必学句子**。

### 3. 🎮 3 个互动小游戏 + 顶部圣诞星星进度条
1. **听音找礼物（Listening Challenge）**：自动播放英文单词或句子，从 3 张大图卡片中找出正确答案；支持「混合 / 单词 / 句子」三种模式。
2. **交通工具大救援（Transport Match）**：根据故事里的状况（礼物全甩飞了、洋娃娃摔坏了、礼物冻成冰块了、超速被抓了、安全送完所有礼物），匹配正确座驾（Truck / Bike / Convertible / Sleigh）。
3. **圣诞快递员点读台（Role-Play Soundboard）**：大号彩色角色扮演按钮（系好安全带、装上礼物、敲门送礼、出发吧驯鹿、圣诞快乐、安全第一、我有个主意、太想雪橇了），触发双语语音、欢呼音效与彩带动画。

顶部圣诞星星进度条每答对一题或完成互动就会点亮一颗金星，集满 **10 颗星** 将触发圣诞庆祝弹窗与欢呼音效（进度通过 `localStorage` 保存在本地浏览器中）。

## 🔊 语音与音效
- **Web Speech API (`speechSynthesis`)**：自动选择 `en-US` 与 `zh-CN` 语音，语速适配幼儿跟读。
- **Web Audio API**：纯代码合成清脆叮咚（答对）、节日欢呼号角（通关/点读台）与柔和提示音（答错），支持一键静音与飘雪开关。

## 🚀 本地使用与 GitHub Pages 部署

无需安装 Node.js 或任何依赖，直接用浏览器打开 `index.html` 即可使用。

如需一键创建公开仓库 `diana-christmas-learning`、推送 `main` 分支并启用 GitHub Pages（需已安装并登录 GitHub CLI `gh`）：

```bash
cd diana-christmas-adventure
gh repo create imhitao-arch/diana-christmas-learning --public --source=. --remote=origin --push
gh api -X POST repos/imhitao-arch/diana-christmas-learning/pages -f build_type=legacy -f source[branch]=main -f source[path]=/
```

部署完成后，访问地址为：
`https://imhitao-arch.github.io/diana-christmas-learning/`

## 📄 文件结构

```text
diana-christmas-adventure/
├── index.html   # 单文件零构建完整应用（HTML + CSS + JS）
└── README.md    # 项目说明与部署指南
```
