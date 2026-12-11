# 上游来源与第三方许可

本仓库于 2026-10-05 从以下上游版本整理技能文件，并保留原始版权声明。

| 本地目录 | 上游仓库 | 对应提交 |
| --- | --- | --- |
| `skills/finesse-ui` | [mouse-lin/finesse-skill](https://github.com/mouse-lin/finesse-skill) | [5050b6c71e27b829d1b3087d2be889d29c60db00](https://github.com/mouse-lin/finesse-skill/commit/5050b6c71e27b829d1b3087d2be889d29c60db00) |
| `skills/finesse-term` | [mouse-lin/finesse-term](https://github.com/mouse-lin/finesse-term) | [139200b884b761da9fca4cc3baaa3d58fd64107c](https://github.com/mouse-lin/finesse-term/commit/139200b884b761da9fca4cc3baaa3d58fd64107c) |
| `skills/finesse-brief` | [mouse-lin/finesse-brief](https://github.com/mouse-lin/finesse-brief) | [d1f45618b605587b882a20d72eb0d8ec666990bd](https://github.com/mouse-lin/finesse-brief/commit/d1f45618b605587b882a20d72eb0d8ec666990bd) |

## 技能许可

三个技能的原始许可证均为 MIT：

> Copyright (c) 2026 西瓜同学

完整许可证保留在仓库根目录与每个技能目录的 `LICENSE` 中，确保技能单独分发时仍带有原始许可。

## 本仓库的调整

- 保留三个 `SKILL.md` 及上游脚本、数据、参考资料、示例的原始内容。
- 将 `finesse-ui/agents/openai.yaml` 的展示描述改为中文，保留其他已有字段。
- 为 `finesse-term` 和 `finesse-brief` 添加 `agents/openai.yaml`，提供中文展示描述。
- 补充本仓库的中文 README、安装与打包说明及来源信息。

## 示例中的 GSAP 与 ScrollTrigger

`skills/finesse-ui/examples/lib/gsap.min.js` 和 `ScrollTrigger.min.js` 随上游示例一同分发。文件中的 GreenSock 版权与许可声明保持原样；它们遵循 [GSAP Standard License](https://gsap.com/standard-license)，不因技能使用 MIT 许可证而改变。
