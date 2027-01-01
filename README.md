# AI 提示词写法库 · ai-prompt-craft-library

> ⭐ **Support This Project**
>
> [![GitHub stars](https://img.shields.io/github/stars/oeaf/ai-prompt-craft-library?style=social)](https://github.com/oeaf/ai-prompt-craft-library)
> [![GitHub forks](https://img.shields.io/github/forks/oeaf/ai-prompt-craft-library?style=social)](https://github.com/oeaf/ai-prompt-craft-library)
>
> 如果这个项目对你有用，欢迎点个 ⭐ Star！你的支持是我持续更新的动力 ❤️

专门收藏**写得好的提示词本身**——不是收藏工具，也不是收藏教程，而是收藏「这种提示词为什么有效、以后怎么照这个方式写」。

每篇固定三段：

1. **原文**：完整保留，出处链接写在文件头，版权归原作者。
2. **写法拆解**：这篇好在哪，逐条说清结构与手法。
3. **可复用骨架**：抽成换题材可套的模板，下次写同类提示词直接套。

## 收录规则

- 只收成体系、成品效果已被验证的好提示词（有成片/成品对照优先），零散金句不收。
- 每篇一个文件，放在 `prompts/`，文件名 `YYYY-MM-DD-主题-作者.md`。
- 新篇追加时同步更新下面目录；分类（视频 / 生图 / 游戏 / 写作）在目录表里标注。
- 原文只作学习参考；商用或再发布前请确认原作者授权。

## 目录

| 日期 | 分类 | 提示词 | 一句话 |
| --- | --- | --- | --- |
| 2026-12-24 | 视频 | [NPR×PBR 分区域混合渲染游戏 PV（Cara卡拉）](prompts/2026-12-24-npr-pbr-game-pv-caravfxaigc.md) | 面部头发 100% NPR、服装环境 100% PBR 分工写死，材质写物理行为，物态变化当招式，分镜到秒带焦距 |
| 2026-12-25 | 游戏 | [单文件 3D 小游戏 STILLBREAK（JasonMichalas）](prompts/2026-12-25-stillbreak-single-file-game-jasonmichalas.md) | 先写体验命题再写场景，七地点逐个锚点，本版范围与失败重生单独成节，无尽模式以修订节追加 |
| 2026-12-25 | 视频 | [橡胶人通勤记 · 逐镜复刻稿（Eva @e2iwe）](prompts/2026-12-25-rubber-commute-shot-by-shot-e2iwe.md) | 39 秒短片拆 34 镜，每镜生图+视频双提示词；先提炼「受力点固定、只夸张一个动作」规律再逐镜，时间码对齐剪辑表 |

| 2026-12-25 | 生图 | [Muse 自然实拍自拍 3000 字提示词（@noahvisualsx）](prompts/2026-12-25-muse-realistic-selfie-3000-noahvisualsx.md) | 先定氛围方向再堆细节，脸与妆分开、发型写结构量化、服装按打版顺序、姿势与相机分离且给数值锚点，故意降画质、负面逐条点名翻车项 |
| 2026-12-25 | 生图 | [七段式电影感人像提示词（@Alexvhyn）](prompts/2026-12-25-seven-part-cinematic-portrait-alexvhyn.md) | 学 Noah 后摸索的模块化打法：主体极简锚点不堆五官、瞬时动作、视线微表情、材质、故事道具、微观场景方向光、焦段胶片，与 3000 字量化派互为对照 |
| 2026-12-25 | 视频 | [Muse 视频生成前置导演流程提示词（@Juzi6869）](prompts/2026-12-25-muse-video-director-workflow-juzi6869.md) | 生成前九步闸门：九宫格分镜图实出、一致性锁定、风险分级预检、连续性逐对查、未确认不调用模型不耗额度 |
| 2026-12-25 | 视频 | [人物定妆参考图锁脸法（@HadiATG666）](prompts/2026-12-25-character-sheet-lock-face-hadiatg666.md) | 先做多角度+9表情定妆图当身份证、双图上传、动作按秒拆、负面逐条点名；脸变先修参考图不重抽 |
| 2026-12-27 | 写作 | [Cloudflare Worker 从零部署指令提示词（Warp.yaml 节点订阅服务）](prompts/2026-12-27-cloudflare-worker-deploy-agent-prompt.md) | 先给参照仓库再给任务，命名避风控与不动存量项目写第一条，绑定名大小写逐项写死，部署后自动初始化双凭证，接口实测吐清单才交付三件套 |
| 2026-12-29 | 生图 | [Midjourney 风格图鉴 10 套（Leo @double_burger_2）](prompts/2026-12-29-midjourney-style-atlas-10-double-burger-2.md) | 风格交给 --p/--sref 代码、中文提示词只写主体+光影质感锚点，每套带四色配比与同码3题材实测，选码先筛色系再试一张 |
| 2026-12-30 | 游戏 | [网页游戏画面升级 5 个渲染术语提示词（@mikewty，@Jackmudr 转述）](prompts/2026-12-30-game-rendering-terms-5-mikewty.md) | 别说「更真实更高级」，用体积光/PBR/平面反射/大气透视/电影景深点名渲染技术，逐项实现+截图对比+查帧率 |
| 2026-12-30 | 生图 | [海报构图大法 10 图（阿磊 @yangleiocx3）](prompts/2026-12-30-poster-composition-10-yangleiocx3.md) | 10 法共用一个红衣小人锚点，构图/对比/力量三课，口号+三步骤+可抄 MJ 提示词，交界线即落点 |
| 2026-12-30 | 写作 | [让 Muse 学会的 20 种心理学效应（@0xjackkk）](prompts/2026-12-30-psychology-effects-20-0xjackkk.md) | 10 图喂 Muse 装人性框架，每效应六栏（核心/机制/场景/示例/提示词/重点）自带不编造护栏，选3个效应写方案并标注 |
| 2026-12-31 | 游戏设计 | [20 个游戏上瘾机制（@gognaa）](prompts/2026-12-31-game-addiction-mechanics-20-gognaa.md) | 20 张图解卡每卡带可粘贴提示词/案例/常见错误，挑 3 个喂 AI 改代码关卡；附转录 skill 链接 |
| 2027-01-01 | 写作 | [Muse 私人网盘搭建两段式提示词（搞机零距离/疯先生）](prompts/2027-01-01-muse-personal-cloud-drive-prompt-gaojilingjuli.md) | 先只读盘点环境（容量/配额/持久化贴原始输出）再八模块规格施工，每模块即验收面；附三处与 Muse 实际机制对不上的修正注 |
## 怎么用这个库

写新提示词前先翻目录找同类：套它的骨架，换你的题材、角色与场景；拆解里点名的手法（渲染分工、材质物理、负面逐条点名、范围边界）逐项对照自查。不要原样照搬原文内容——学的是写法。
