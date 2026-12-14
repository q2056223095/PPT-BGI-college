---
brand_id: bgi-education-center
kind: brand
summary: 华大教育中心（BGI-College）品牌身份预设——青蓝主色、华大造福字体、封面与页脚 Logo、正式机构口吻，用于项目介绍、招生与课程方案、合作对接及汇报培训类演示文稿
primary_color: "#00ACD2"
---

# 华大教育中心 Brand Specification

> Identity-only preset. No SVG page roster — pages are composed freely under these constraints.

## I. Brand Overview

| Property | Value |
|---|---|
| Brand Name | 华大教育中心（英文 BGI-College） |
| Use Cases | 华大教育中心对外与对内的演示文稿：项目与机构介绍、招生与课程方案、科研与产业合作对接、汇报与培训材料 |
| Tone | 正式、机构口吻，兼具生命科学专业感与教育温度 |
| Sources | 助销 PPT《【2026.10.12】华大教育助销PPT.pptx》（38 页，2026-10-12 版）；Logo 集「华大教育logo-20250729」RGB 版（2025-07-29）；机构官网 https://bgi-college.cn/ |

## II. Color Scheme

| Role | HEX | Provenance | Notes |
|---|---|---|---|
| primary | `#00ACD2` | fact | Logo SVG 中唯一的填充色，机构青蓝 |
| accent | `#30C0B4` | approx | 助销 PPT 中观测到的青绿辅助色，用于第二序列与点缀 |
| text | `#595959` | approx | 助销 PPT 中出现最多的正文灰 |
| bg | `#FFFFFF` | approx | 默认浅色演示底 |
| surface | `#F1F9FB` | approx | 助销 PPT 中出现的浅青底，可用于卡片与模块底 |
| border | `#DEE0E3` | approx | 助销 PPT 中出现的分隔线灰 |

只有 `primary` 是从官方 Logo 资产中读到的字面值；其余均为助销 PPT 的观测值，不得当作官方品牌规范对外引用。主色饱和度高，不用于正文文字；正文与标题的重量由文字灰与黑色承担，主色只标记关键元素。不要为该品牌发明 success / warning / error 语义色。

## III. Typography

| Role | Family | Weight |
|---|---|---|
| title | `华大造福粗体, 微软雅黑, sans-serif` | 600–700 |
| body | `华大造福细体, 微软雅黑, sans-serif` | 400 |

华大造福字体为机构自有字体（英文对应 BGI Bold / BGI Medium），PPT Master 不自动嵌入字体；目标机器未安装时回退到微软雅黑。若需在外部场合保证字体一致，请确认目标机器已安装该字体，或统一改用微软雅黑。

## IV. Logo

- File: `../images/bgi-education-logo.svg`
- Usage: cover + every-page footer

- 默认呈现主体为「华大教育 / BGI-College」图形双语组合；页脚等小尺寸场景改用文字双语版 `../images/bgi-education-logo-text.svg`。
- 两份资产画布均为 1920×1080，图形未铺满画布，摆放时按可见图形范围裁切或保留留白，不要拉伸变形。
- 反白版 Logo 暂未纳入本预设；深色背景页面如需使用，需先确认后再加入。
- 商标限制：华大教育与 BGI-College 为机构注册商标，不得变形、改色、拆解或与其他标识组合使用。
- 固定页脚：每页保留「2026 华大教育中心 All Rights Reserved　未经授权 禁止散布、分发或复制」版权与禁止散布声明。

## V. Voice & Tone

- Formality: formal
- Person: 我们 / 您（中文）
- Emoji: forbidden
- Abbreviations: spell-out-first

- 沿用机构既有的标语式表达（如「华大教育，人才摇篮」「解读生命奥妙，谱写产业华章，体验精彩人生」），但正文保持正式叙述。
- 数据、结论与荣誉须标注来源；不使用夸张承诺或未核实的对比表述。
- 面向外部合作方与监管/评审场合时，优先使用机构全称「华大教育中心」。

## VI. Icon Style

- Preference: linear

建议统一使用 `tabler-outline` 线性图标族，全篇保持同一族与同一线宽；图标仅用于标示角色、状态或关系，不作装饰。

## VII. Visual Assets

- `../images/bgi-education-logo.svg` — 图形 + 中英文组合 Logo（默认呈现主体）
- `../images/bgi-education-logo-text.svg` — 纯文字双语 Logo（页脚小尺寸场景）
- 未纳入：反白版 Logo（尚未确认使用场景）；助销 PPT 中的 DNA 封面主视觉与课程配图（属具体内容素材，不属于品牌身份资产）
