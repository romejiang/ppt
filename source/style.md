一、 全局风格定义 (Global Style Identity)
用途： 告知 AI 整体视觉规范，确保所有页面调性统一。

Prompt: Style: Professional Corporate Minimalism / Tech-Blue Business. Color Palette: > - Primary: #2B65EC (ZTO Blue) for titles and accents.

Background: #FFFFFF (Pure White) or #F5F7FA (Ultra-light Gray-Blue).

Text: #1A1A1A (Header), #666666 (Body). Typography: Bold Sans-serif (e.g., Inter, PingFang, or Helvetica). Visual Rules: High whitespace, 16px-20px rounded corners for all containers, subtle soft shadows (blur: 15px, opacity: 0.08), and a "breathable" layout.

二、 页面布局指令 (Layout & Components)
用途： 针对不同功能的页面提供具体的结构化描述。

1. 封面页/标题页 (Cover Page)

Prompt: Layout: Split-screen or asymmetrical. Elements: Left side contains bold #2B65EC title and subtitle; right side features a high-definition business/logistics photo with a 20% blue gradient overlay. Include a minimalist logo placeholder at the top-left.

2. 多模块数据页/内容页 (Card-based Content)

Prompt: Layout: Multi-column card layout. Container: Rounded rectangles (#FFFFFF) with #E9F0FF light blue border or soft shadow. Logic: Use icon + short bold title + concise bullet points. Maintain strict alignment and equal padding (approx 40px) within cards.

3. 数据可视化/图表页 (Data Visualization)

Prompt: Style: Flat 2D or Isometric 3D (frosted glass texture). Charts: Use thin-line bar charts or semi-transparent pie charts. Color Logic: Use a gradient from #2B65EC to #E9F0FF. Label fonts must be small and clean (#999999).

三、 视觉资产生成提示词 (Visual Assets)

1. 商务实景背景 (Photography)

Prompt: High-end logistics hub or modern corporate office, wide angle, bright natural lighting, blue and white color grading, clean aesthetic, 8k resolution, professional photography style --ar 16:9.

2. 示意图/图标 (Icons & Diagrams)

Prompt: Minimalist line icons, 2px stroke width, ZTO Blue (#2B65EC), corporate tech style, vector style, white background, no shadows, simple geometric shapes.

四、 页面逻辑与内容结构 (AI Agent Directive)
用途： 引导 LLM (如 Claude/GPT) 按照模板逻辑撰写文案。

Prompt (System Role): 你现在是一位专业的 PPT 策划大师。请遵循以下逻辑输出内容：

结论先行： 每页标题必须是一个核心观点，而非通用词（如：不要用“公司介绍”，改用“中通股份：中国领先的快递服务供应商”）。

数据支撑： 尽量将信息颗粒化，提取关键数字（如：2024年件量、市值、分公司数量）。

模块化描述： 将复杂流程拆解为 3-4 个并列的卡片模块。

禁止冗长： 每行字数不超过 15 字，每页正文点位不超过 4 个。

五、 色值与参数速查表
主色 (ZTO Blue): #2B65EC

浅背景色: #E9F0FF

圆角值 (Border Radius): 16px / 20px

投影 (Shadow): 0 4px 15px rgba(43, 101, 236, 0.1)

字体大小建议: 标题 32pt+, 正文 14-18pt, 标注 10pt


所有的 svg 主标题使用 思源宋体 字体
主标题文字颜色是中通的蓝色。居左。
所有页面不要页码
所有页面背景都是透明的


先和我讨论 PPT 的内容、大纲和风格，有我同意后，再开始生成。