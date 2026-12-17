# 画风锚点库（Style Presets）

整套户型图在生成过程中，选定一个画风后必须**逐字冻结**，严禁中途更换形容词。

---

## 1. `cozy-jp-kr-home-comic`（默认 — 视频同款治愈系日韩纯 2D 手绘平涂家居漫画）

- **适用场景**：小红书/抖音室内设计对比图文、年轻业主/家庭全屋方案展示、最具亲和力与烟火气。
- **视觉特征**：**彻底去除 3D 写实材质与渲染光影**（杜绝“3D 效果图加描边+贴二维小人”的割裂感）；天花、木饰面、沙发、地毯、窗帘与人物全部统一为**纯 2D 清晰细黑/深棕钢笔线稿 + 干净哑光色块平涂（Ligne Claire / 韩系生活条漫风格）**，仅用极简手绘线条交代木纹/帘褶/植物叶片，画面明亮通透，人物与空间浑然一体。
- **冻结英文 Prompt 锚点**：
  ```text
  Completely redraw the entire room from Reference Image 1 as a 100% pure 2D hand-drawn Japanese/Korean lifestyle comic illustration (ligne claire / cozy editorial webtoon style). CRITICAL MATERIAL OVERRIDE: Strip away ALL photorealistic 3D rendering textures, raytraced lighting, glowing LED gradients, realistic velvet sheen, micro-cement noise, photorealistic wood grain, and soft 3D ambient occlusion shadows. Every architectural surface and furniture piece — ceiling, beams, walls, walnut wood panels, sheer curtains, velvet sofa, marble coffee table, rug, and plants — MUST be fully translated into clean, uniform thin dark-ink hand-drawn outlines and crisp flat matte pastel/warm solid color fills with minimal 2-tone flat cel-shading, using the EXACT same 2D comic drawing style as the characters so the people and room look seamlessly drawn by the same illustrator. Simplify complex textures into clean flat matte colors with occasional delicate ink lines (e.g. crisp vertical ink lines for wood paneling and curtain folds, simplified flat graphic leaves for plants). Use bright, airy, even natural daylight with subtle flat paper warmth — zero 3D render residue.
  ```

---

## 2. `warm-watercolor-sketch`（淡彩手绘建筑速写风）

- **适用场景**：偏高端、文艺、诧寂/法式/原木风全案设计汇报。
- **视觉特征**：钢笔淡彩线稿、透明水彩轻晕染、保留建筑手绘透气感与自然笔触。
- **冻结英文 Prompt 锚点**：
  ```text
  Transform the photorealistic 3D interior rendering in Reference Image 1 into an architectural pen-and-watercolor hand-drawn illustration. Use crisp fine-liner ink outlines with light, transparent watercolor washes, warm sunlit highlights, soft natural shadows, subtle cold-pressed watercolor paper texture, and clean editorial storybook charm.
  ```

---

## 3. `ghibli-cozy-storybook`（吉卜力温暖绘本风）

- **适用场景**：亲子家庭、三口之家、四代同堂、带庭院/大阳台的温馨住宅。
- **视觉特征**：细腻柔和的手绘水粉质感、通透阳光感、丰富温暖的生活细节。
- **冻结英文 Prompt 锚点**：
  ```text
  Transform the photorealistic 3D interior rendering in Reference Image 1 into a warm Studio Ghibli-inspired hand-painted storybook illustration. Use gentle hand-drawn outlines, soft gouache and painterly shading, warm golden natural sunlight streaming through the space, cozy rich textures on fabrics and wood, and a nostalgic, heartwarming family atmosphere.
  ```
