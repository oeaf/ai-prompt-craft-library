# 20 个游戏上瘾机制（@gognaa 图解卡，@clanhj611 推荐喂 AI）

> 来源：https://x.com/gognaa/status/2137959034422776174 （2026-12-29，20 张卡）；推荐帖 https://x.com/clanhj611/status/2138313230862913611
> 要点整理版，非原文转载。每卡原结构：Abstract/图解/How to build it/可粘贴提示词/Seen in/常见错误。
> 已有人转录成 Claude Code skill：https://github.com/luisMDev/game-mechanics-skill （非官方，机制与提示词归 Gogna）

## 用法（clanhj611 三步）
1. 把帖子/本文给 AI 读懂 20 个机制；2. 结合自己的游戏挑 3 个最适合的；3. 让 AI 对照代码与关卡把机制改进去。

## 20 机制速查
1. Risk and Reward 风险收益：安全慢路 1 币、危险快路 3 币，奖品贴近危险、选择前展示两者（Burnout）
2. Press Your Luck 见好就收：未落袋分翻倍递增，可随时 Bank，失败全失（Tony Hawk）
3. Combo Meter 连击条：倍率+计时衰减，失误清零，断连醒目（鬼泣风格评级）
4. Perfect Timing 完美时机：窄 Perfect 区暴击，窗口可读、反馈即时（只狼格挡）
5. Pick One of Three 三选一：升级三选改变打法、不可全拿（Hades 祝福）
6. Synergy 协同：火+油、电+水，部件单用有用、组合更强、玩家自发现
7. Hard Counters 硬克制：克制环显著、外观可辨、弱势有操作空间（火焰纹章武器三角）
8. One Resource Two Uses 一资源两用：同能量攻或疗，稀缺+压力下即时抉择（空洞骑士灵魂）
9. Telegraphed Danger 预警危险：红圈先于伤害、形状即范围、躲开给反击窗（Hades Boss）
10. Power Spike 战力跃升：先弱后陡升、跃升可感知、随后提挑战（Metroid 新能力）
11. Comeback 翻盘：落后方得机会不送胜、帮助隐藏（马车道具）
12. Closing Space 缩圈：安全圈缩小逼相遇、圈外持续伤害（Fortnite 风暴圈）
13. So Close 差一点：失败显示差距/新纪录/还差几分，立即再来（Flappy Bird 近失）
14. Instant Retry 瞬间重开：一键重生无菜单、死因清楚（Celeste）
15. Surprise Reward 惊喜奖励：随机有保底、开箱仪式感、稀有度可见
16. Race Your Ghost 幽灵竞速：与最佳成绩幽灵同场、实时差距（马车计时赛）
17. Hidden Shortcut 隐藏捷径：线索若隐若现、发现给实质奖励（魂系探索）
18. Tension and Release 张弛：高压后真安全休整、再逐步升压（求生之路 AI 导演）
19. Tools That Open the World 工具开图：钩爪炸弹滑翔开旧区新路、工具多用途（旷野之息）
20. Systems That Collide 系统碰撞：写规则不写脚本、新元素连两个系统、保留有趣漏洞（旷野之息）

## 写法拆解
- 每机制一张卡：图解先行、实现要点三条、一条可直接粘贴给 AI 的提示词、一个经典案例、一个常见错误——喂 AI 时不用再解释背景。
- 机制命名全是动词短语，AI 一听就知道要改什么。

## 可复用骨架
```
读这 20 个机制，针对我的游戏【玩法/平台/单局时长】挑最适合的 3 个，
逐个说明：加在哪、改哪些代码/关卡参数、预期提升什么（完播/重开/分享），
然后直接动手改，改完给我验收方法。
```
竖屏小游戏优先候选：So Close、Instant Retry、Press Your Luck、Combo Meter、Surprise Reward。
