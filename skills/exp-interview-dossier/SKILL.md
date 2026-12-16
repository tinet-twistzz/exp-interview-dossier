---
name: exp-interview-dossier
description: "Deconstruct an unfamiliar or forgotten internship/project experience from screenshots, text, or a resume PDF; restore its commercial loop via interactive diagrams; prune indefensible black-box bullets into a clean final resume version; and build a standalone interactive HTML interview dossier with domain sandboxes and Q&A drills. Use when a user provides an experience snippet or lost-memory context to align with their resume, simplify for interview survivability, or package into an interactive HTML prep handbook. Do not use for standalone resume layout/PDF rendering or pure chat-only mock interviews."
---

# 经历拆解与交互式面经手册

把“拿来对标或回忆模糊”的实习/项目材料，按 **精准提取 → 去耦合对齐 → 商业闭环图解 → 去虚留实定稿 → 可交互 HTML 手册交付** 五步，转化成用户真正讲得通、扛得住连环追问的求职资产。

## 核心工作流（按需进入对应阶段）

### 阶段 1 · 精准提取与原始核验
- **截图 OCR 防错**：遇到小字高密度简历截图时，先裁剪并放大目标区块（如 `sips` / Pillow）再用视觉检查逐字确认，不要凭模糊整图猜测数据与专有名词；原文明显笔误（如错别字、重复语病）先如实指出再建议修正。
- **个人简历基准读取**：同时读取用户现有 PDF/文档简历（如 `pdfplumber` 提取文本并按需渲染页面核对），掌握其真实技能栈、实习时间线与表达风格。

### 阶段 2 · 去耦合能力对齐（严禁跨经历硬缝合）
- **只对齐底层能力基因，绝不缝合其他实习项目名**：参考目标经历只能借用用户真实具备的通用方法论（如 `SQL` 口径对齐、多维看板、评测与 Badcase 归因、Workflow 与 LLM 解耦、实验归因意识），**严禁把用户其他公司/项目的特有系统名或做法嫁接进当前经历**。
- **保持业务独立自洽**：目标经历必须依靠自身业务上下文就能把前因后果讲圆。

### 阶段 3 · 商业闭环还原与图解破盲
- **先翻译商业本质**：当用户表示“看不懂某一段/忘了在干嘛”时，先用大白话回答三件事——**卖什么产品/服务、谁来买单、上下游各环如何把钱赚回来**，再解释专有名词。
- **动态机制用交互图解代替文字堆砌**：遇到蓄水池余量、阈值松紧与 ROI 权衡等动态概念，用交互式流程图/状态切换图呈现（如对比“稳态均衡 vs 阈值过严断流 vs 盲目扩量亏钱”），并支持点击节点查看具体职责与抓手。

### 阶段 4 · 去虚留实（抗拷打剪裁）与口径定稿
- **剔除高风险黑盒**：主动与用户筛选掉难以考证、容易被顺藤摸瓜问穿的细节（如部门级 KPI 测算、复杂成本/ROI 分摊口径、缺乏样本的跨省区实验或精细标签画像），只保留逻辑闭环、可凭自身技能底座接招的要点。
- **总述与分点强一致性**：用户一旦删减或修改了某条经历点（例如删掉某项工具或运营落地），**立刻同步重写开头“主要工作”总述**，杜绝出现总述写了但正文没有展开的漏洞。
- **时间线与抬头排查**：核对新旧经历起止月份是否与用户已有实习重叠、部门抬头是否准确，给出错开建议或合规衔接话术。

### 阶段 5 · 交付独立可交互 HTML 面试手册
- 当用户要求将定稿经历沉淀为可交互 HTML 复盘手册及面试官追问库时，先读取 [references/interactive-dossier-spec.md](references/interactive-dossier-spec.md) 再构建。
- 交付物应保存至当前工作区面向用户的输出目录（如 `outputs/`），并在本地无头浏览器完成交互与响应式排版验证后再交付。
