# 网页游戏画面升级：5 个图形渲染术语提示词（@mikewty 原帖，@Jackmudr 转述）

> 来源：Mike Yan @mikewty 2026-12-27 原帖 https://x.com/mikewty/status/2137124212347212060 ；Jack @Jackmudr 2026-12-30 转述帖 https://x.com/Jackmudr/status/2138069329254174878 。演示游戏《Sera in Space》（Codex + Three.js，浏览器直跑）。
> 本篇为要点整理版、非原文转载；完整原文与 Before/After 视频见原帖链接。

## 核心观点

别反复对 AI 说「画面更真实、光影更高级、画质更高」——形容词让 AI 猜「高级感」是什么，浪费 token。改用游戏开发专业术语点名渲染技术，AI 一听就知道戳哪。

## 5 个术语与提示词大意

1. **Volumetric lighting（体积光）**：加入体积光与 god rays，阳光穿过树冠和雾气，随相机移动产生视差。
2. **Physically based rendering / PBR（基于物理的渲染）**：PBR 材质按粗糙度/金属度设定表面，真实反射 + 随视角变化的菲涅耳效应。
3. **Planar reflections（平面反射）**：水面/地面实时镜像建筑、树木和天空。
4. **Atmospheric perspective（大气透视）**：远景逐渐变淡、偏蓝，增强纵深。
5. **Cinematic depth of field / DOF（电影级景深）**：主体清晰、背景柔和虚化，突出主体。

## 用法（原帖方法）

Claude Code / Codex / Antigravity 通用：把 5 组提示词交给 AI，结合当前项目逐项实现；每完成一项就渲染截图、对比优化前后画面、检查帧率变化，再进下一项。

## 写法拆解

- **术语代替形容词**：每个词对应一个可实现的渲染管线特性，AI 不用猜审美、直接落代码。
- **逐项验收闭环**：一项一截图一比帧率，画面收益和性能代价当场可见，不堆完再调。
- **Before/After 对照演示**：五段视频逐项展示同一场景开关该技术的差别，说服力来自对照不来自形容词。

## 可复用骨架

```
不要只说「更真实/更高级」。按下面 5 项逐项升级我的 [Three.js/引擎] 游戏画面，
每完成一项：渲染截图、和上一版对比、报告帧率变化，再做下一项。
1. Volumetric lighting：[场景光源] 穿过 [遮挡物/雾气]，带 god rays 与相机视差。
2. PBR：[主要材质] 按 roughness/metalness 设定，真实反射 + 菲涅耳效应。
3. Planar reflections：[水面/地面] 实时镜像 [建筑/树木/天空]。
4. Atmospheric perspective：远景变淡偏蓝，拉开纵深。
5. Cinematic DOF：主体清晰、背景虚化。
```

## 对抖音小游戏线的用法

竖屏小游戏同样适用但要挑：大气透视和景深最便宜（后处理/雾效）、体积光与平面反射最吃帧率，移动端慎开；逐项截图比帧率的闭环照搬。
