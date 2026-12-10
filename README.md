# AI 设计 Skills 合集

整理日期：2026-12-10。本仓库汇集六个来源项目的技能与依赖，可供支持 Skills 的 AI Agent 安装。GitHub 保存技能文件；上传仓库不会自动在 Codex 中启用。

| 来源 | 本仓库技能 | 用途 |
| --- | --- | --- |
| [Canvas Design](https://github.com/anthropics/skills) | `canvas-design` | 海报、静态视觉艺术，包含字体资源 |
| [unslop](https://github.com/heydamir/unslop) | `unslop` | 界面设计打磨；作者 Damir Sokolovsky，CC BY 4.0 |
| [Hallmark](https://github.com/nutlope/hallmark) | `hallmark` | 网站视觉方向与风格参考 |
| [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) | `awesome-design-md` | 品牌设计规范；本仓库新增可调用入口 |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max` | UI/UX 配色、字体、设计体系与检索 |
| [Emil Kowalski Skills](https://github.com/emilkowalski/skills) | `animate`、`emil-design-eng`、`review-animations` 等 | 保留上游全部技能，涵盖动效、交互和设计工程 |

## 安装

安装当前仓库全部技能到 Codex（需 Node.js/npm）：

```bash
npx skills@latest add zhaoyuxin998/skill --agent codex --global --yes
```

只选需要的技能：

```bash
npx skills@latest add zhaoyuxin998/skill --agent codex --global --skill canvas-design unslop hallmark awesome-design-md ui-ux-pro-max emil-design-eng
```

去掉 `--global` 可安装到当前项目。CLI 版本的选项以 `npx skills@latest add --help` 为准；出现选择界面时选择所需技能和 Codex。

也可以让 Codex 使用 skill-installer，从本仓库的 `skills/<技能名>` 路径安装。安装成功后，在下一轮对话中调用；若当前工具尚未刷新列表，开启新对话。

## 使用示例

- 请调用 `$canvas-design`，设计一张新品上市海报。
- 请调用 `$unslop`，优化这个界面的排版、配色和细节。
- 请调用 `$hallmark`，设计一个有明确视觉风格的产品官网。
- 请调用 `$awesome-design-md`，参考 Stripe 的设计规范制作订阅产品落地页。
- 请调用 `$ui-ux-pro-max`，为 SaaS 后台建立设计体系。
- 请调用 `$emil-design-eng` 或 `$animate`，优化卡片交互与页面过渡。

## 依赖、来源与更新

技能本体与参考文件均已入库，不依赖 Git 子模块。上游内容按快照保留；版本和原始路径见 [SOURCES.json](SOURCES.json)。各目录保留原始许可证，不将第三方内容统一改为本仓库许可。Awesome DESIGN.md 的 `SKILL.md` 为本次新增适配入口，其余技能正文保持上游版本。

不同技能可能需要 Python 3、Node.js、浏览器、图像服务 API 或额外依赖；应按该技能说明按需配置。入库不代表这些运行环境或付费服务已配置。目录结构与基本检索已验证，尚未逐个执行真实设计任务。
