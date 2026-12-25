# 单文件 3D 小游戏制作提示词 STILLBREAK（JasonMichalas）

> 来源：https://github.com/JasonMichalas/stillbreak 的 PROMPT.md（Production prompt），成品在线版 https://jasonmichalas.github.io/stillbreak/
> 收录：2026-12-25。原文完整保留在下方「原文」一节，出处归作者；「写法拆解」与「可复用骨架」为本库整理。仓库未见 LICENSE，学结构与写法，不直接搬代码。

## 为什么好（写法拆解）

1. **先写体验命题，再写场景**：开篇不是功能清单，是一句可玩的处境——「城市停在被巨浪吞没前一秒，你有辆 BMX 和全世界的时间」，且明说不要倒计时/竞速/强制任务。所有后续规格都为这句服务。
2. **色彩与可读性写死**：陶土/黄铜/琥珀对青蓝巨浪，主角夹克是最饱和的暖色，并要求小尺寸压缩视频里也能读出人、车、浪——为传播媒介反推美术。
3. **世界按地点逐个给画面锚点**：七个街区每个一段，只写最标志性的景物与光（鲸鱼腹下、教堂彩窗、悬空车厢），不堆设定集。
4. **主角写动作物理，不写颜值**：肩膀松弛、膝盖交替、落地前重心转移、手握车把与脚踩踏板的约束点、车轮转速与距离匹配。
5. **明确划掉不做的**：文末 Scope 一节写清第一版只做 960 米连通赛道，自由漫游、结构破坏、完整流体物理、进车厢不在本版——提示词里写边界，成品才不失控。
6. **失败体验单独成节**：骑出边缘不设空气墙，人车按当前姿态碎成方块、1.5 秒回检查点、清转向输入防二次摔——把「输了怎么办」写成规格。
7. **无尽模式是后加的修订节**：Riptide 一节单独定义无尽浪筒（无终点门、只回收远处段落、可掉头可摔出两侧），说明这份提示词是迭代出来的，修订以追加章节方式留痕。

## 可复用骨架（做 AI 小游戏套这个结构）

```
【体验命题】一句话处境 + 明确不要什么（倒计时/竞速/强制任务）
【视觉总纲】主色对位 + 主角最醒目 + 小屏/压缩下可读性要求
【核心机制】一个标志性系统（如 Time Wake 影响场）如何被玩家感知
【地点清单】逐个地点一段：标志性景物 + 光 + 玩家在此做什么
【主角】服装锚点 + 动作物理（重心/约束点/延迟）+ 操作学习曲线
【影片与声音】如需宣传片：时长、帧率、分辨率、音乐构成
【本版范围】只做什么、明确不做什么
【失败与重生】输的判定、反馈演出、重生位置与输入处理
【模式修订】无尽/新模式以追加章节定义，不改前文
```

## 原文

# STILLBREAK — The Last Second
## Creative brief

Design a playable third-person BMX adventure in a city suspended one second before a colossal wave consumes it. Let the player take a bicycle anywhere along a continuous route without a countdown, races, checkpoint hoops or compulsory missions. Build a beautiful, frightening place where the urge to look around competes with the urge to go faster.

The city is Port Aurelia. Every clock reads 18:47:03. Terracotta, faded plaster, brass and amber light sit against a vast curling wall of aquamarine water. The rider's jacket is the strongest saturated warm color. The viewer should read the bicycle, rider and wave even on a small compressed video.

Begin high above the coast. Put a huge blue whale in the air above the rider. Suspend a tilting container ship against the wave behind it. The rider accelerates toward a rooftop lip. A clock tower passes on one side, then rooftops fall away to reveal the flooded avenue and the cathedral. Use the actual playable camera and world from the first moment of the ride. Preserve the sound of the tire leaving wet stone.

## The island of motion

Design an influence field around the rider, the Time Wake. At low speed, beads of water tremble and drift. At speed, the tires split curtains of suspended seawater. A passing vehicle resumes its fall, a shoal moves, a whale stirs. Make the reaction local and legible. Include a way to trigger a wider pulse. The ambitious version remembers where the rider has disturbed the city, can wake large structures and allows the entire wave to move for one second at the end.

## Seven places

**Hanging Gardens.** Begin among planters, olive trees, umbrellas and terracotta roofs. Place wet tile, mineral deposits, cables, drainage grates and railings within touching distance. Far below, vary the roofline and the spacing of buildings. Break up the skyline with clock towers and coastal infrastructure. Let the first jump feel impossibly high without punishing a missed landing.

**Glass Avenue.** Make the water skin smooth enough to mirror the sunlit shops. Leave islands of dry, scuffed paving. Build shop interiors at real depth behind striped awnings. Give stores distinct names. Add lit lamps, dark window recesses, shutters, metal railings, balconies, café chairs and floating luggage. A tram should pass across the frame above the road. Reflections must track changes in viewpoint.

**Drowned Cathedral.** Build a long nave in warm limestone. Layer columns, ribs, brass trim, stained glass and suspended chandeliers. Make the spaces between each pair of bays a rhythm as the player travels through them. Leave a line of sight toward the bright exit. Reflect the architecture below the bicycle. Place a school of bright fish between columns. Give the building its own tone with echoes and a bell response.

**Floating Express.** Lift the path above the city. Mount rails and repeat catenary supports with electrical cables and pale bands of light. Keep the structure narrow enough to feel exposed. Suspend carriages at different angles, with window gaskets, lights and visible bogies. The long-term goal is to enter a carriage and jump through its broken end.

**Leviathan.** Let the rider approach a whale whose outline is unmistakable from a distance. Construct the animal around a long muscular body with a subtly arched back. Add mottled dark skin, throat folds, tapered pectoral fins and wide flukes. Animate the eye with the rider's approach. Create a quiet beat in the music beneath the belly. Make the surrounding shoals look small.

**Inside the Wave.** Build a single continuous displaced surface under both tires that rolls up into an overhead breaking wave. Keep the rider framed beneath the crest. The player should be able to see the funnel change shape as they carve across it and look back.

**Inverted Harbor.** Hang the biggest cargo ship over the route. Break up its silhouette with individual containers, an upper bridge, mast, two-tone hull paint and huge metal propellers. Place a passenger aircraft beyond the harbor. Set up a final jump into the sun. Let the camera orbit far enough to reveal the rider high above the city.

## The hero

Create Kai in an orange technical jacket, graphite trousers, a small backpack, reflective helmet and off-white gloves. Emphasize movement with loose shoulders, alternating knee lift and visible weight transfer before a landing. Maintain grip targets on the handlebar and ankle targets at the pedals. Let elbows bend and legs straighten naturally. Rig the bicycle separately from the rider so the steering assembly and bars can rotate independently. Include wheel spokes, tread, hubs, pegs, chain, crank, pedals, saddle and brake line. Match rotation to distance. Keep both tires visible on ordinary stretches.

Make learning easy. Start with a bunny hop. Add a combination of spins, flips, wheel balances, hand releases, barspins, tabletop, no-footer, can-can and variations. Every trick should start from a plausible posture and return to it before the tires touch the ground. Keep ride speed predictable. Offer a photo mode so people can inspect the world at their own pace.

## Film and audio

Create a seamless minute-long ride. Start moving immediately. Reveal the city through a rooftop backflip, race beneath hanging traffic, carry momentum through the cathedral, traverse the railway, approach the whale and ride the wave into the harbor. Finish with a double rotation and a camera orbit. Use a deterministic frame clock, sample motion at 120 Hz, and record 3,600 distinct frames at 3840 × 2160. Use a clean, wide composition without a HUD.

Write an original ambient electronic motif and build it with bass, pulsing percussion, harp, strings and distant brass. Thin the arrangement around the whales. Add moving air, tire texture, a freewheel tick, landing thumps, scattering droplets, whale calls and the resonant interior of the cathedral. Test phone-size compression in motion and keep the high-quality original separate.

## Scope of the first edition

This prompt describes the design target. The playable version focuses the ride on a connected 960-meter course. It uses stylized procedural geometry, planar wet reflections, an opaque wave shader and local time effects. Free city traversal, structural destruction, full fluid physics, entering the train, airplane and shops, and persistent world changes are outside this build.

## Water contact revision

Make the ride feel like skimming on water skis. Keep the wheel hubs clear while the bottom of each tire cuts the chop. At speed, drive a fine bow splash off the front tire and throw a taller rooster tail off the back. Turning should load the outside spray and lean the rider into the arc. On takeoff, the last spray should keep moving in world space while the wake disappears behind the bike. On re-entry, briefly sink the tires, compress the legs and throw an expanding pulse of whitewater. Listen to the contrast between the airborne phase and the splash. Use a deep continuous breaker, a narrow water hiss and a stereo spray layer shaped by speed and steering. Let the mechanical wheel sound return when the rider leaves the wave.

Shoot a separate 12-second wave run at 4K60. Show the approach and the waterline in the same take, then get down to wheel height. Catch a whale through the lip. Show a backflip in the barrel, the wake recovering at touchdown and the rider carrying speed onto the road. Check the motion at reduced bitrates before delivery.


## Open edges and the cost of a miss

Let the rider go past the edge without a camera wall or invisible steering clamp. At the point of failure, break the bike, helmet, jacket and wheels into a cloud of cubic pieces. Sample the live pose and material colors. Carry some of the rider's velocity into the scatter, keep the blocks readable for a moment and then let them fall with gravity. Give the effect a low impact, a short descending digital rattle and a rising restart sound. Respawn automatically at the last safe checkpoint 1.5 seconds after the miss. Clear the steering input. Carry on immediately if the player is still pedalling.

For the Aftershock run, make both edges of the wave playable risks. Aim for a single 60-second run. Show detailed timber shutters, glowing shop interiors and apartments with deep balconies before climbing to the railway. Enter the wave too aggressively and wash out. Let the crash finish in frame, resume on the approach and land a backflip on the second pass. Keep the camera and music moving through the retry.

## Riptide

Add a separate endless surfing route with no finish gate. Keep the two tire contact points, carved foam, spray and the rider's lean tied to the same rolling body of water. Open and close the barrel as successive crests pass. Send whales through the viewing window between the lip and the promenade. Show real depth between the clock towers, balconies, shutters, pilot boats and the wave. Only recycle distant sections. Let the player turn around, jump, surf without pedaling and wipe out through either edge. Let the rider tip out of the riding line before the bike breaks into blocks. Return the player to the moving crest after 1.5 seconds, centered with steering neutral.

Create a one-minute widescreen 4K60 edit with a jet overhead, water in view on the first frame and contact within seven seconds. Show a failed line and the recovery. Use the gliding city section for contrast, then spend the last twenty seconds continuously riding the endless wave. Keep the rider moving through the last frame. Score the ride at 144 BPM with a drop in intensity during the crash, splashes timed to landings and a full arrangement on the return to water.
