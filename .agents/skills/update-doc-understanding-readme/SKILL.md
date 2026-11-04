---
name: update-doc-understanding-readme
description: 更新 Awesome-Document-Understanding 仓库的 README.md，检索并核实文档理解与多模态方向的新论文，按现有分类和格式增量收录。
---

# 更新论文 README

## 默认范围

- 先读取仓库根目录的 `README.md` ，用户未指定时间时，检索执行当天往前 90 天公开的相关工作，用户指定的时间、栏目、数量或论文链接优先。
- 优先收录文档理解、OCR、文档解析、多页文档、表格和图表理解的工作，再补充现有模型系列和其他栏目中相关的重要进展。默认最多新增 15 篇，按相关性和贡献选择，不凑数量。
- 这是近期增量更新，不代表已补齐所有历史遗漏。用户要求补齐某段时间时，按该范围检索。

## 检索与核实

1. 根据当前 README 的栏目和模型系列开展联网检索。主题可用 document understanding、document parsing、OCR、document VQA、multimodal LLM、visual grounding、video understanding；模型系列名以文件实际内容为准。
2. 搜索结果用于发现候选，写入前打开 arXiv 摘要页、论文原文、会议官网或作者/机构官方页面核实。核对英文标题、论文链接、作者机构、首次公开日期及可选的官方代码链接。不要仅凭搜索摘要或记忆添加。
3. 新增 arXiv 论文统一使用不带版本号的 `https://arxiv.org/abs/...` 链接，日期取 v1 提交日期；没有论文的官方技术发布使用官方页面及发布日期。
4. 机构依据论文署名或官方说明，沿用 README 中的常见简称；无法确认则省略机构字段。标题、链接或日期无法确认的候选暂不写入，空着即可。代码链接只收录已核实的官方仓库，不新增空的 `Code` 占位符。
5. 使用规范化论文 ID/链接及标题交叉去重，arXiv 的 abs/pdf、www 和版本号差异视为同一篇。同一栏目不重复添加；Milestone 中的工作若直接涉及文档、定位或视频任务，可同时收录于一个最相关的专题栏目。不要仅因大厂迭代模型属于多模态模型，就重复收录到 MLLM。若同一链接对应不同标题，先核实，不直接按链接删除条目。

## 分类与写入

沿用当前英文标题、目录、emoji 和 `<details open>` 折叠块，不整体重排历史条目。

| 栏目 | 收录范围 | 分组方式 |
| --- | --- | --- |
| Milestone | 以大厂模型系列的重要版本、迭代发布和技术报告为主，跟踪各家模型演进 | 模型系列 |
| Document Understanding | OCR、文档解析、布局、表格/图表、多页理解及相关数据集和评测 | 年份 |
| MLLM | 以高校、科研机构提出的多模态研究模型、训练方法和推理方法为主，跟踪学术研究进展 | 年份 |
| Grounded MLLM | 视觉定位、区域理解、指代和空间推理 | 年份 |
| Video LLM | 视频理解与视频语言模型 | 年份 |

### Milestone 与 MLLM 的区别

- 这是本仓库的整理口径，不是两种互斥的模型类型：Milestone 关注模型系列的版本演进，MLLM 关注科研模型与方法创新。
- 大厂通用模型系列的迭代报告优先放入 Milestone，例如 Qwen、GPT、Gemini 的新版本；高校或科研机构的研究模型及方法优先放入 MLLM。
- 高校与企业联合署名时，结合论文主要贡献判断：系列新版本发布归 Milestone，研究新架构、训练或推理方法归 MLLM；不只按是否有企业署名决定。
- Document Understanding、Grounded MLLM、Video LLM 按任务分类，可收录企业或高校工作。专题明确的研究优先放入对应专题，不再重复放入通用 MLLM。
- 已有 Milestone 中的 LLaVA、InternVL 等科研系列属于历史收录，不因这一区分自动删除或整体迁移。用户要求整理历史分类时，再逐项处理。

- 每篇新增工作选择最合适的栏目；需要跨栏目收录时，遵守上述去重及分类规则。
- 在对应分组内按日期从新到旧插入。缺少年份时，按现有样式创建年份块；新模型系列仅在确实适合 Milestone 时创建。不新增无关顶层栏目。
- 新条目格式如下，会议和代码信息仅在已核实时追加，日期采用 `YY.M.D`：

```markdown
- [English Paper Title](https://arxiv.org/abs/xxxx.xxxxx) **(Institution)** | YY.M.D
- [English Paper Title](https://arxiv.org/abs/xxxx.xxxxx) **(Institution)** | YY.M.D | CVPR26 | [Code](https://github.com/owner/repo)
```

- 发现旧条目有明确事实错误，可以依据一手来源局部修正，并在结果中附依据；不进行无关的格式清理，不因页面暂时无法访问而删除旧论文。
- 用户要求“只预览”时，展示拟新增或修正的条目，不修改 README。

## 完成检查与反馈

检查本次 diff：只包含相关增补和有依据的修正；标题与链接匹配、分组和日期正确、没有新增重复、Markdown 链接和 details 标签完整。执行 `git diff --check -- README.md`，区分既有问题和本次引入的问题。

用中文简要汇报检索时间范围、各栏目新增数量、修正项及来源、未核实或未覆盖的部分。没有合适新内容时保持文件不变，如实说明；不要宣称已穷尽全部论文。

## 调用示例

- `$update-doc-understanding-readme`：按默认范围更新。
- `$update-doc-understanding-readme 只更新 Document Understanding，查最近 30 天`。
- `$update-doc-understanding-readme 补充 2026 年以来的论文，最多新增 30 篇，先只预览`。
