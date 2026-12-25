# 告别 AI 塑料感：七段式电影感人像提示词（@Alexvhyn）

- 出处：https://x.com/Alexvhyn/status/2136318521881645078 （2026-12-25，引用的 X 文章《告别 AI 塑料感：用七段式提示词写出电影感人像》https://x.com/i/article/2136028266352046081 ；作者自述学习 Noah 小姐姐后摸索的模块化人像提示词，各模型通用，示例模型 Seedream 5.5）
- 分类：生图（真人人像）
- 版权：原文归原作者，仅作学习参考

## 原文

人像图有“AI 味”，不只是画质的问题：人物、动作、光线和场景之间如果缺少具体关系，画面就容易显得生硬。与其堆砌 8K、masterpiece 之类的标签，不如用七段自然语言把画面描述清楚。
下面用 Seedream 5.5 的左右对比图拆解每一段。想沿用参考人物的脸，可以上传一张正面参考照，再把这句放在提示词开头：
Keep the same young East Asian woman's face and natural features from the reference photo.

第一段：主体锚点
写人像最容易踩的第一个坑，就是把“大眼睛、鹅蛋脸、高鼻梁、黑长直”全堆进提示词里。模型一旦按这些词去画，不仅长成千篇一律的网红假脸，连参考照也锁不住。正确做法是只给一个极简中性主语（a young East Asian woman），把外貌空间留给参考图，正文直接文生图也更自然。
本段核心词：`a young East Asian woman`
 
A young East Asian woman in a soft cream knit top, natural candid daylight by a window, authentic subtle skin texture, calm poised gaze toward the camera, 50mm f/1.4 portrait on Kodak Portra 400 film.

第二段：瞬时动作
不写动作时，人物常会双手垂在身侧，站得很僵。试着描述一个正在发生的瞬间：迈步、回头、拢发或端杯。画面有了动作的方向，人物也更自然。
手部动作一次写一到两个即可。把拿咖啡、拉裙子、挥手全塞进去，很容易多出一只手。
本段核心词：`caught mid-stride, carrying a woven straw tote in her left hand while raising her right hand lightly to catch wind-tousled hair`
 
Caught mid-stride along a sunlit Paris limestone street, a young East Asian woman walking gracefully in a flowing cream linen dress carrying a woven straw tote in her left hand while raising her right hand lightly to catch wind-tousled hair, turning back over her shoulder with an effortless candid smile, golden afternoon backlight, 50mm f/1.4 on Kodak Gold 200.

第三段：视线与情绪
单写 happy 或 big smile，模型容易画出僵硬的露齿笑，甚至拉变原本的脸型。把情绪拆成转头角度、视线落点和克制的微表情，画面会更自然。
比如微仰头看飘雪、唇角轻扬，人物便有了电影里的故事感，锁脸也更稳定。
本段核心词：`tilts her face gently upward looking off-frame with a serene, restrained poetic half-smile and glistening eyes`
 
In softly falling powdery winter snow, a young East Asian woman tilts her face gently upward looking off-frame with a serene, restrained poetic half-smile and glistening eyes, delicate snowflakes resting on her lashes and cream wool scarf, luminous bright snow bounce light, 85mm f/1.4 on Fuji Pro 400H.

第四段：穿搭与材质
只写白色毛衣、黑色外套，模型常给出光滑、没有纹理的布料。写 oversized 西装时，亚洲女生的肩膀也容易变宽变壮。
把面料写具体：chunky cable-knit wool、cashmere、ivory silk；再加 delicate slim natural shoulders，衣服纤维和轻盈的肩线就更清楚了。
本段核心词：`delicate slim natural shoulders, chunky cable-knit wool sweater and a loosely draped crimson cashmere scarf`
 
A young East Asian woman with delicate slim natural shoulders wearing a richly textured cream chunky cable-knit wool sweater and a soft loosely draped crimson cashmere scarf, tactile knit fibers catching warm soft window side light, serene gentle smile, 85mm f/1.8 on Kodak Portra 400.

第五段：故事道具
同一风格的人像连拍 20 张，怎样让姿势不重样？可以给每张图配一个让人记得住的道具：复古胶片机、透明雨伞、可颂、仙女棒，或凤梨罐头。
手里有东西，摆放更自然，画面也更有生活感。如果画面里有招牌或镜子，记得写清准确单词和镜面朝向，避免乱码或光学穿帮。
本段核心词：`holds a classic silver-and-black vintage 35mm film camera up with both hands near her cheek, peering playfully past the viewfinder`
 
At a sunlit Parisian outdoor antique flea market surrounded by gilded frames and brass curiosities, a young East Asian woman in an olive linen blouse holds a classic silver-and-black vintage 35mm film camera up with both hands near her cheek, peering playfully past the viewfinder with a charming smile, warm dappled sunlight, 85mm f/1.4 on Fuji Pro 400H.

第六段：微观场景与方向光
场景别只写“在巴黎街边”。把镜头里的细节补上：左岸的藤椅咖啡桌、奶油色石灰岩墙面。
光线也写清方向和冷暖：午后暖金色逆光勾出发丝，脸颊留柔和阴影。比一片惨白平光更有层次。
本段核心词：`Parisian Left Bank sidewalk bistro table with woven rattan chairs, warm golden late-afternoon backlight rims her hair`
 
Seated at an intimate Parisian Left Bank sidewalk bistro table with woven rattan chairs and creamy limestone storefronts softly behind her, a young East Asian woman in a cream cable-knit sweater and crimson cashmere scarf gently lifts a steaming white espresso cup beside a golden croissant, as dramatic warm golden late-afternoon backlight rims her hair and sculpts soft warm shadows across her cheek, 50mm f/1.4 on Kodak Portra 400.

第七段：镜头焦段与胶片介质
最后写上镜头和胶片：前者影响空间压缩感，后者影响色彩。不写时，画面容易像手机广角直出，前后一样锐利、发灰。
试试 85mm f/1.4 的浅景深搭配 Kodak Portra 400：背景化成奶油散景，暖调肤色和颗粒感也出来了。
快速选择：暖金阳光用 Portra 400 / Gold 200；清冷雪景用 Fuji Pro 400H；霓虹夜景用 Cinestill 800T。
本段核心词：`shot on an 85mm f/1.4 lens on Kodak Portra 400 analog film with rich organic grain`
 
Cinematic film portrait along the stone balustrade of a Parisian bridge in soft diffused late-afternoon natural daylight with no harsh sun flare, a young East Asian woman in a cream top and crimson wool scarf turning gently toward the camera with a calm natural expression, creamy shallow-depth optical bokeh softly melting the distant Parisian limestone buildings and river bridge into smooth airy tones, clean balanced natural skin tones, shot on an 85mm f/1.4 lens on Kodak Portra 400 analog film with fine organic grain.

七段式人像提示词结构
把前面的内容合在一起，七段式结构可以这样理解：
1｜主体锚点：交代人物是谁，例如 a young East Asian woman。
2｜瞬时动作：描述一个瞬间，手部动作最多两个。
3｜视线与微表情：交代转头方向和克制的神态。
4｜穿搭与面料材质：写明材质和自然垂坠。
5｜故事道具：用 1–2 个具象小物增加故事感。
6｜微观场景与方向光：写具体角落，以及逆光、侧光或冷暖对比。
7｜焦段与胶片：选择 35/50/85mm 焦段和 Portra、Fuji 或 Cinestill 的色彩。
 
以后看到喜欢的电影画面，可以试着从这七个部分拆解，再组合成自己的提示词。
一张人像，也能讲出一个故事。

## 写法拆解

1. **反标签堆砌**：AI 味不只是画质问题，是人物、动作、光线、场景之间缺少具体关系；堆 8K/masterpiece 不如七段自然语言把关系写清。与 noahvisualsx 的 3000 字长提示词是同一源头、两种打法：Noah 是极致细节量化，Alex 是模块化克制——主体只给极简中性主语，外貌空间留给参考图。
2. **主体锚点极简化**：只写 a young East Asian woman，不堆大眼睛/鹅蛋脸/高鼻梁——堆了必成千篇一律网红假脸，且锁不住参考照。锁脸句放开头：Keep the same ... face and natural features from the reference photo。
3. **瞬时动作**：写正在发生的瞬间（迈步、回头、拢发、端杯），手部动作一次一到两个，多了多一只手。
4. **视线与微表情拆开写**：不写 happy/big smile（僵硬露齿笑、拉变脸型），写转头角度、视线落点、克制微表情（微仰头看雪、唇角轻扬），锁脸更稳。
5. **穿搭写材质**：chunky cable-knit wool、cashmere、ivory silk 具体面料才有纤维纹理；加 delicate slim natural shoulders 防 oversized 把肩写壮。
6. **故事道具**：每张配一个记得住的道具（胶片机、透明雨伞、可颂、仙女棒），手有东西摆放自然、连拍不重样；画面有招牌/镜子要写清准确单词与镜面朝向防乱码穿帮。
7. **微观场景+方向光**：不写「在巴黎街边」，写左岸藤椅咖啡桌、奶油色石灰岩墙；光写方向与冷暖（午后暖金逆光勾发丝、脸颊留柔影），忌惨白平光。
8. **焦段与胶片收尾**：35/50/85mm 定空间压缩，胶片定色彩——暖金阳光 Portra 400/Gold 200、清冷雪景 Fuji Pro 400H、霓虹夜景 Cinestill 800T。不写则像手机广角直出、发灰。
9. **每段给核心词+完整例句**：七段各配一句可直接抄的英文核心词和一条完整提示词，学结构的同时能立刻套用。

## 可复用骨架（电影感人像，模块化）

```
[锁脸句，可选] Keep the same <人物> face and natural features from the reference photo.
1 主体锚点：a young East Asian woman（极简中性主语，不堆五官标签）
2 瞬时动作：caught mid-stride / turning back over her shoulder / raising one hand to ...（手部动作 ≤2）
3 视线与微表情：tilts her face gently upward looking off-frame, restrained half-smile（转头角度+视线落点+克制表情）
4 穿搭与材质：delicate slim natural shoulders, <具体面料> sweater, loosely draped <材质> scarf
5 故事道具：holds a <具象小物> with both hands near her cheek（1–2 个，招牌写清单词）
6 微观场景与方向光：<具体角落细节>, warm golden late-afternoon backlight rims her hair（方向+冷暖）
7 焦段与胶片：shot on an 85mm f/1.4 lens on Kodak Portra 400 analog film with fine organic grain
```
