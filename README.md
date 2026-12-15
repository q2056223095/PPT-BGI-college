<p align="center">
  <img src="assets/bgi-education-logo.png" alt="华大教育中心" width="360">
</p>

# 华大教育PPT助手

把源材料（PPT / PDF / Word / Excel / 网页 / Markdown）转成**原生可编辑 PPTX** 的 AI 助手，定制默认套用**华大教育中心**品牌。

本项目基于开源工具 PPT Master 定制，保留其全部生成能力，并做了三处华大教育定制。

## 华大教育定制

| 定制项 | 说明 |
| --- | --- |
| 默认品牌 | 未指定设计方式或模板时，第 1 阶段预选 `bgi-education-center`（华大教育中心）品牌 |
| 品牌模板 | `skills/ppt-master/templates/brands/bgi-education-center/`：品牌色、华大造福字体、Logo、固定页脚版权行 |
| 关闭自动更新 | `scripts/update_repo.py` 已停用，避免上游更新覆盖本地定制 |

如果你明确指定自由设计或其他模板，确认页会按你的要求初始化。你也可以在确认页上改选。

## 快速开始

### 环境要求

- Python 3.10 及以上（本机在 3.12.12 验证通过）
- 依赖见 `requirements.txt`

```bash
python -m pip install -r requirements.txt
```

### 用法

在支持 Agent Skills 的客户端中打开本目录，直接说：

> 用华大教育PPT助手做一份 PPT，材料在 xxx

在 Codex 中打开仓库根目录后，只上传 Word 或 PDF 也会启动默认流程。制作前先确认**给谁看、希望达到什么目的、采用什么模板**，再确认设计方向。确认页打不开、缺少 Flask 或在无法访问本地页面的云环境运行时，会在聊天中提供选项并等待回复。即使选择快速生成，也须先确认一次。可在 Codex 的技能列表里选择 `bgi-ppt-assistant` 显式启动。

如果提示缺少 Flask，请在 Codex 执行项目脚本使用的 Python 环境中运行上面的安装命令，再运行 `python -m pip show Flask` 检查安装结果。

## 能力一览

- 源材料解析：PPT、PDF、Word、Excel、网页、Markdown
- 内置模板库：22 个品牌模板、14 种风格、7 套版式、2 套 Deck
- 输出为原生 DrawingML 形状的 PPTX，文字、图形、表格、图表都可在 PowerPoint 中继续编辑
- 支持逐页动画、备注与旁白配音、AI 配图

## 品牌规范摘要

| 项目 | 规范 |
| --- | --- |
| 主色 | `#00ACD2` |
| 辅助色 | `#30C0B4` |
| 正文灰 | `#595959` |
| 浅底 / 边框 | `#F1F9FB` / `#DEE0E3` |
| 标题字体 | 华大造福粗体（回退微软雅黑） |
| 正文字体 | 华大造福细体（回退微软雅黑） |
| Logo | 封面 + 每页页脚 |
| 页脚版权行 | `2026 华大教育中心 All Rights Reserved　未经授权 禁止散布、分发或复制` |

完整规范见 `skills/ppt-master/templates/brands/bgi-education-center/templates/design_spec.md`。

## 目录结构

```
skills/ppt-master/                          工具本体（工作流、脚本、模板库）
  templates/brands/bgi-education-center/    华大教育中心品牌模板
  scripts/                                  生成、校验、导出脚本
projects/                                   生成工程目录（默认不上传）
assets/                                     品牌 Logo
```

## 常见问题

**打开 PPT 后字体不对？**
华大造福粗体/细体未安装时，PowerPoint 会用系统字体替代，个别行可能重新折行。安装品牌字体后显示正常。

**想换别的品牌或风格？**
在第 1 阶段确认页手动改选即可。

**怎么同步上游更新？**
自动更新已关闭。需要同步时手动执行 git 操作，或从上游重新下载后重新套用本地定制。

## 许可

本项目保留上游 PPT Master 的 `LICENSE`。第三方依赖的许可说明（含 PyMuPDF 的 AGPL 条款）见 `skills/ppt-master/requirements.txt` 中的注释。
