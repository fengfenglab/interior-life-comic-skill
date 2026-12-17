---
name: interior-life-comic
description: >-
  将室内设计 3D 效果图批量转化为治愈系手绘生活漫画插画，同时 100% 锁死原图空间结构、透视与硬软装布局，
  并按客户真实家庭人口构成（如单身女性带狗、情侣养猫、三口之家、四代同堂等）定制固定动漫角色与生活动线。
  当用户发来室内效果图、要求「效果图转漫画/插画」「给效果图加人/加宠物」「按客户家庭构成生成家居漫画」时使用。
---

# Interior Life Comic（室内效果图转定制生活漫画 Skill）

本 Skill 专为室内设计提案、小红书/抖音对比图文打造：在 **100% 锁死原效果图室内结构** 的前提下，将冷峻的 3D 样板间转译为温暖治愈的手绘生活漫画，并植入符合客户家庭人口构成的固定动漫角色与日常互动。

---

## 核心铁律（不可违背）

### 铁律 1：绝对锁死空间结构（ZERO STRUCTURAL DRIFT）
1. **必须传原图作为主参考图**：每次调用 `image-generator`（Nano Banana）生成房间漫画时，**必须**把原始室内效果图作为 **Reference Image #1（主结构锁）** 传入，严禁纯文生图。
2. **禁止改变任何室内结构与大件布局**：
   - 墙体、梁柱、吊顶造型、门窗位置与大小、地面拼花/木地板走向、护墙板/木格栅、瓷砖纹理必须与原图 **1:1 严格对齐**。
   - 沙发、床、餐桌椅、茶几、边几、吊灯、电视柜、卫浴镜柜、淋浴隔断、装饰挂画的**位置、数量、造型与主色系**必须严格保留，禁止挪动、删减、拉宽或替换为其他款式。
   - 相机机位、视角高度、透视消失点、画面长宽比必须与原效果图完全一致。
3. **仅允许的合法变化**：
   - 将写实 3D 渲染材质转译为目标手绘漫画线条与色彩质感；
   - 适度提亮偏暗的室内自然光，营造明亮温暖的居住氛围；
   - 仅在原图**已有的合理活动空位**（如床面、沙发座面、餐椅、地毯、台盆前、过道）自然放入人物、宠物及极少量合理手持小物（水杯、书本、毛巾、抱枕、餐具），人物遮挡背景家具时必须符合真实透视与人体比例，**绝不能为了塞下人物而拉伸房间或移开家具**。

### 铁律 2：三层解耦 + JSON 冻结机制
整套户型图生成前，先建立一份结构化项目档案（保存在对话或项目目录中），严格分为三层：
1. **`style_anchor`（画风层 — 全套冻结）**：整套户型逐字保持不变。默认采用 [style-presets.md](./references/style-presets.md) 中的 `cozy-jp-kr-home-comic`（治愈系日韩手绘生活漫画风）。
2. **`household_cast`（客户家庭人设层 — 全套冻结）**：基于 [household-presets.json](./references/household-presets.json) 或客户口述定制，锁定每位家庭成员及宠物的年龄、发型、眼镜/配饰、居家穿搭色系、体型比例，整套户型逐字冻结。
3. **`room_shot`（单房间分镜层 — 逐张替换）**：每张效果图仅修改该层的「原图空间清单」「出场人物子集」「生活互动动作」，禁止改写前两层。

### 铁律 3：先出「角色设定表（Character Sheet）」，再批量转绘房间
- 当本次需要转绘 **≥ 2 张房间效果图**，或客户为 **多人家庭（如三口之家、四代同堂）** 时：
  1. **先生成 1 张白底全家福角色设定图**（`character_sheet.png`）：所有家庭成员与宠物并排正面站姿全身像，采用已锁定的 `style_anchor`，确保每人发型、服装、身高差清晰可辨。
  2. 展示给用户确认（若用户未要求暂停确认且明确要求直接出全套，则自检通过后直接进入下一步）。
  3. 转绘每一张房间效果图时，**同时传入两张参考图**：
     - **图 1（主结构锁）**：当前房间原始效果图（100% 锁死空间与家具）；
     - **图 2（人物外观锁）**：`character_sheet.png`（100% 锁死出场人物与宠物的长相穿搭）。

### 铁律 4：多人家庭按空间合理分配出场人数（防拥挤、防崩脸）
- 严禁把四代同堂（6~8人）强行塞进每一张小空间图里。按空间尺度分配：
  - **大客厅 / 客餐厅 / 开放式公区**：可安排 **3~6 人 + 宠物**（例如长辈在沙发喝茶、夫妻在餐桌备餐/互动、孩子在地毯玩耍）。
  - **主卧 / 次卧 / 老人房 / 儿童房 / 书房**：安排 **1~3 人**（贴合该房间实际居住者，如主卧=夫妻、老人房=爷爷奶奶、儿童房=孩子+长辈陪伴）。
  - **卫生间 / 阳台 / 玄关 / 厨房小空间**：安排 **1~2 人（+1只宠物）**，保持画面透气与透视准确。

---

## 标准执行工作流（5 步）

### Step 1：收集输入与确认家庭构成
向用户确认（如用户已提供则直接进入下一步）：
1. **待转绘的效果图文件**（单张或多张）；
2. **客户家庭人口与宠物构成**（可直接选内置预设：`单身女性+狗` / `情侣+双猫` / `三口之家` / `四代同堂`，或自由描述人数、年龄、宠物、穿搭偏好）；
3. **画风选择**（默认视频同款 `cozy-jp-kr-home-comic`，如需水彩/绘本风可切换）。

### Step 2：锁定「画风 + 客户人口 JSON」并生成角色设定图
1. 读取 [style-presets.md](./references/style-presets.md) 和 [household-presets.json](./references/household-presets.json)。
2. 生成本次项目的 `household_cast` 摘要（列出每个成员的 ID、称呼、年龄、发型、固定居家服装、宠物特征）以及**每个房间的出场人物与动作分配表**。
3. 若为多图或多人家庭，调用 `image-generator` 生成 `character_sheet.png`，并用 `read_file` 自检无多余肢体、服装清晰、人物区分度高。

### Step 3：逐张读图解析空间骨架
对每张原始效果图先用 `read_file` 仔细观察，提取并记录以下 **空间锁定清单（Spatial Lock Checklist）**：
- 房间功能（客厅/主卧/餐厨/卫浴等）与原图宽高比；
- 不可变动硬装（墙面颜色、木饰面/格栅、吊顶/横梁、门窗/百叶窗、地板/地砖）；
- 不可变动大件家具与装饰（按左→中→右列出沙发、床、桌椅、边几、吊灯、挂画、绿植的颜色与位置）；
- 安全放人区域（明确指出每个出场角色具体坐在/站在哪个现成家具或空位上）。

### Step 4：构造强约束 Prompt 并调用 `image-generator`
调用 `image-generator` 时，必须传入：
- 参考图 1：当前房间原始效果图；
- 参考图 2（如有）：`character_sheet.png`。

Prompt 必须包含以下 4 段核心结构（英文编写效果最稳，结构约束放最前）：
1. **Strict Structural Lock（最前，最高权重）**：
   `STRICT SPATIAL LOCK: Use Reference Image 1 as the exact architectural and interior blueprint. Keep 100% of the room's architecture, walls, ceiling beams, windows, flooring, camera angle, perspective, and every piece of furniture (exact shape, position, count, color, and proportions) completely unchanged. Do NOT move, remove, resize, or redesign any wall, door, window, lamp, sofa, bed, table, chair, cabinet, or wall art.`
2. **Art Style Translation（冻结的 `style_anchor`）**：
   从 [style-presets.md](./references/style-presets.md) 逐字复制对应画风描述。
3. **Characters & Lived-in Action（仅放本房间出场子集）**：
   明确说明：`Insert ONLY the following characters from Reference Image 2 into the existing empty spaces of Reference Image 1, keeping exact faces, hairstyles, outfits, and realistic human scale relative to the furniture:` + 逐个角色的位置与自然动作。
4. **Negative Guardrails（防篡改 & 防写实残留底线）**：
   `Do NOT alter room layout, do NOT add new furniture, do NOT change perspective, do NOT crop differently. NO photorealistic 3D rendering textures, NO 3D ambient occlusion or realistic raytraced shadows on ceiling/rug/sofa, NO "2D cartoon characters pasted onto a 3D photo" look — the entire room must be 100% flat 2D hand-drawn comic art. No distorted faces, no extra limbs, no text or watermarks.`

### Step 5：强制视觉质检与自动返工（结构 + 画风双重对比）
每生成一张漫画图后，**必须**用 `read_file` 查看成图并与原效果图逐项比对：
- [ ] 墙体、门窗、吊顶、地板走向是否 100% 未变？
- [ ] 沙发/床/餐桌/吊灯/挂画/边几等核心家具的位置、数量、色系是否 100% 未变？
- [ ] **空间是否彻底去除了 3D 写实材质感**（天花、地毯、木饰面、沙发均为纯 2D 线稿+平涂，与人物画风完全融为一体，无“效果图套描边滤镜+贴纸小人”割裂感）？
- [ ] 人物/宠物比例与坐姿是否真实自然（没有巨人化/缩小、悬空或误坐边几/穿模）？
- [ ] 出场人物长相、发型、服装是否与 `character_sheet.png` 一致？

**只要前 3 项（空间结构/家具布局/纯 2D 去写实化）出现任何明显漂移，立刻指出偏差并加强约束词重新生成该张图，绝不敷衍交付。**

---

### Step 6（进阶选配）：一键合成 2D×3D 暖光扫屏卡点视频 + 高点击封面
当整套户型的 2D 生活漫画全部质检通过后，可直接帮用户合成适合**甲方汇报 / 小红书 / 抖音**的卡点视频与封面：
1. **按归家动线排序**：推荐按 `入户玄关 ➔ 客餐厅 ➔ 茶室/书房 ➔ 主卧 ➔ 儿童房 ➔ 老人房` 编排全屋动线，并将每张 2D 漫画与原高分辨率 3D 效果图做 1:1 自动匹配。
2. **音乐卡点与节奏控制**：
   - 分析 BGM 节拍（如 123 BPM，4/4 拍），按 **每间 8 拍（约 3.9 秒：前 4 拍展示 2D 生活漫画 ➔ 第 5 拍重音触发 0.36s 暖光扫屏丝滑显影成 3D 实景效果图 ➔ 后 4 拍展示 3D 实景）** 剪辑，全片控制在 **1 分钟内**，从容有呼吸感。
3. **双比例高点击率封面**：
   - **视频片头/片尾（4:3 奢雅暗调版）**：2D×3D 对半柔焦底图 + 香槟金双线画框 + 思源宋体案名；
   - **小红书/视频号独立封面（3:4 & 4:3 黑金高点击版）**：上方高清无遮挡 2D 漫画 + 中间深炭黑金腰封（纯白加粗思源宋体 + 双层深黑投影主标题）+ 下方高清 3D 实景，0.3 秒传达反差爽点。

---

## 配套参考文件
- 画风锚点库：[style-presets.md](./references/style-presets.md)
- 客户人口构成 JSON 模板：[household-presets.json](./references/household-presets.json)
