# exp-interview-dossier

经历拆解与交互式面经手册 Skill：将拿来对标或回忆模糊的实习/项目材料（截图、文本或简历 PDF），转化为逻辑自洽、扛得住连环追问的求职资产与单文件离线 HTML 面试手册。

## 核心工作流

1. **精准提取与原始核验**：对高密度截图裁剪放大核验数字与专有名词，并结合个人现有简历把握真实技能栈与时间线。
2. **去耦合能力对齐**：只迁移通用工程/产品方法论（如口径对齐、多维看板、Badcase 归因、Workflow 解耦），不跨公司硬缝合项目名。
3. **商业闭环还原与图解破盲**：先说清“卖什么、谁买单、上下游怎么闭环”，再用交互图解拆解动态机制。
4. **去虚留实与口径定稿**：剔除难以考证的黑盒表述，保证开头总述与分点严格一致，并排查时间线重叠风险。
5. **交付独立可交互 HTML 面试手册**：生成单文件离线可用的复盘手册（支持 `file://` 打开），包含全链路业务浏览器、各经历点交互排障/策略沙盒，以及带掌握进度与随机抽问的自测题库。

## 仓库结构

```text
.
├── .gitignore
├── README.md
└── skills/
    └── exp-interview-dossier/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            └── interactive-dossier-spec.md
```

## 安装方式

### 使用 Codex Skill Installer

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo tinet-twistzz/exp-interview-dossier \
  --path skills/exp-interview-dossier
```

### 手动安装

```bash
git clone https://github.com/tinet-twistzz/exp-interview-dossier.git
cp -R exp-interview-dossier/skills/exp-interview-dossier ~/.codex/skills/exp-interview-dossier
```

如使用通用技能目录，也可将 `skills/exp-interview-dossier` 链接或复制到 `~/.agents/skills/exp-interview-dossier` 或 `~/.claude/skills/exp-interview-dossier`。

## 触发示例

在对话中显式调用 `$exp-interview-dossier`，或提供需要拆解的实习截图、旧项目片段与简历 PDF，要求对齐方法论、剪裁抗拷打简历或生成交互式面经手册。
