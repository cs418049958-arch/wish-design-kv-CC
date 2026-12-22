# Banbana Prompt Format

Use this format when `SKILL.md` detects a clear request to replace, convert, rewrite, or output a prompt in Banbana format. A fixed trigger sentence is not required.

## Output Contract

- Write one continuous Chinese natural-language paragraph per direction, inside the copyable `text` block required by `SKILL.md`. Omit scheme names, field labels, explanations, and closing remarks.
- Begin with this sentence pattern: `这是一幅极其精致的商业产品[3D渲染/摄影]作品，专注于展现“[品牌或品类定位]”的品牌概念。`
- Continue in this order: photography or rendering method; placement and scale of the referenced product; composition and product hierarchy; environment, furniture, and props; camera angle and depth; physical support and contact shadows; lighting, materials, color, atmosphere, and finish.
- Keep each paragraph within 500 Chinese characters. After a revision request, output the whole paragraph again.
- Describe only the visual result. Omit the campaign theme, main title, slogan, offer copy, event time, text-layout instructions, and every negative-requirement section.
- Do not output negative-keyword strings or exclusion lists. Convert any essential restriction into a positive visual state. Examples: `产品没有水珠` becomes `图1的产品表面干爽洁净`; `不要漂浮` becomes `图1的产品由稳定曲面承托并形成可信的接触阴影`; `不改变包装` becomes `保持图1的产品原有颜色、材质、结构与标签层级`.
- Preserve concrete visual facts supplied by the user, including aspect ratio, product count, scale, placement logic, camera angle, material behavior, and lighting. Do not invent campaign copy, dates, claims, or products.
- Apply Product Reference Binding to every product entity. Apply Image2 Wording Sanitization to the paragraph even though the negative-requirement field is absent.
- If multiple Banbana directions are requested, use one `text` block per paragraph. If the user explicitly requests direction names, place each name above its block so the copied prompt remains one paragraph.

## Compact Template

这是一幅极其精致的商业产品[3D渲染/摄影]作品，专注于展现“[品牌或品类定位]”的品牌概念。图像采用[摄影或渲染方法]，将图1的[产品或产品合集]置入[核心场景]，[产品占比、构图方向、主次层级与前后关系]。[环境、家具、道具与空间关系]。[镜头角度、景别、纵深、承托方式与接触阴影]。[主光、补光、材质细节、主辅色、空气感与整体质感]。

## Worked Example

这是一幅极其精致的商业产品3D渲染作品，专注于展现“年轻高端香氛生活”的品牌概念。图像采用近距离广角产品摄影手法，将图1的西兰六款产品合集放大置入时尚艺术客厅，沿斜线高低错落、前后穿插，图1的主推产品最靠近镜头，图1的其余产品紧邻聚合，每款图1的产品各出现一次。天空蓝弧形沙发、珊瑚粉脚凳与青柠绿边几近距离裁入画面，以大块曲面环抱图1的产品。镜头略俯并轻微倾斜，前景曲线桌沿拉出纵深，图1的产品由稳定曲面承托，形成可信接触阴影。侧窗日光结合正面柔光，保持图1的产品原有颜色、材质、结构与标签层级，整体鲜亮撞色、清爽通透。
