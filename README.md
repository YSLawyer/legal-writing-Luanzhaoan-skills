# legal-writing-Luanzhaoan-skills

> 基于栾兆安《律师文书写作技能与范例》（第四版）提炼的 **33 个律师文书写作 AI 技能（RIA++ 原子技能）**。

本仓库将一本经典律师文书写作工具书，蒸馏为可被 AI 助手（如 WorkBuddy）直接调用的结构化技能，覆盖民事、行政、刑事、执行、仲裁、合同、家事、房地产、企业登记与破产、法律咨询等常见业务场景。

---

## 来源与作者

| 项目 | 内容 |
|---|---|
| **来源书籍** | 《律师文书写作技能与范例》（第四版），栾兆安 著，法律出版社 |
| **原书著作权** | 归原作者 **栾兆安** 所有（本仓库不构成对其权利的转让或许可） |
| **技能作者 / 整理者** | **杨烁（安徽恒言律师事务所）** |
| **许可协议** | **CC BY-NC-ND 4.0** —— **禁止任何商业性使用**，禁止修改后分发，使用时须署名作者「杨烁」并注明来源书籍 |

> ⚠️ 本仓库仅以「方法论骨架 + 触发场景 + 边界」的形式提炼原书，**书中范例原文未包含在内**。法律文书引用的法条可能基于成书时有效法律，使用前请核对现行有效规定。

---

## 技能列表（33 个，前缀 `legal-writing-Luanzhaoan-`）

### 元技能 / 横切
- `core-structure` — 全书通用三段式文书结构母板
- `language` — 法律语言与说理（措辞 / 论证质量）

### 第一编第一部分 · 民事诉讼（13）
- `complaint` 民事起诉状
- `defense` 民事答辩状
- `agent-opinion` 民事诉讼代理词
- `appeal` 民事上诉状
- `retrial` 民事再审申请书
- `civil-preservation` 财产保全 / 先予执行 / 担保 / 复议申请
- `civil-evidence` 证据调查与鉴定申请
- `civil-party-motion` 当事人地位与程序事项
- `civil-claim-change` 诉讼请求变动与撤诉恢复
- `civil-special-procedure` 特别程序（宣告 / 行为能力 / 监护）
- `civil-personal-protection` 人身安全保护令
- `civil-payment-summons` 督促 / 公示催告程序
- `procedure-app` 诉讼程序性申请书通用写法

### 第一编第三部分 · 行政诉讼（1）
- `admin-litigation` 行政诉讼文书

### 第一编第四部分 · 刑事诉讼（4）
- `criminal-prosecution` 自诉与附带民事诉讼
- `criminal-coercive-measures` 强制措施与检察监督
- `criminal-procedure` 程序与证据申请
- `criminal-appeal-defense` 上诉 / 抗诉 / 申诉 / 辩护代理

### 第一编第五部分 · 执行（2）
- `enforcement` 民事 / 行政 / 涉外执行
- `criminal-commutation-parole` 减刑、假释申请（刑事执行）

### 第二编第一、二部分 · 调解 / 仲裁（3）
- `mediation` 民事调解协议
- `arbitration` 民商事仲裁
- `labor-arbitration` 劳动争议仲裁

### 第二编第四部分 · 合同（3）
- `contract` 合同起草通用母板
- `commerce-contracts-1` 民商事合同（前 10 种）
- `commerce-contracts-2` 民商事合同（后 10 种）

### 第二编第五～八部分（5）
- `family-civil` 家事与其他民事协议
- `real-estate` 房地产业务文书
- `corporate-registration` 企业登记业务文书
- `corporate-bankruptcy` 破产程序业务文书
- `legal-opinion` 法律咨询业务文书

---

## 目录结构

```
release/
├── LICENSE                 # CC BY-NC-ND 4.0 + 来源与版权声明
├── README.md               # 本文件
├── .gitignore
└── skills/                 # 33 个技能目录
    ├── legal-writing-Luanzhaoan-complaint/
    │   ├── SKILL.md        # RIA++ 技能正文
    │   └── test-prompts.json  # 触发 / 不应触发测试用例
    ├── legal-writing-Luanzhaoan-defense/
    └── ...（共 33 个）
```

每个 `SKILL.md` 含六段 RIA 结构：
`R 原文 → I 方法论骨架 → A1 书中的应用 → A2 触发场景 → E 可执行步骤 → B 边界`，
并在 frontmatter 中标注 `source_book` / `source_chapter` / `author` / `license`。

---

## 安装到 WorkBuddy

将 `skills/` 下所需的技能目录，复制到你本地的技能目录之一：

- **用户级**（对所有项目生效）：`~/.workbuddy/skills/`
- **项目级**（仅当前项目）：`<你的项目>/.workbuddy/skills/`

例如：

```bash
# 复制全部 33 个
cp -r skills/legal-writing-Luanzhaoan-* ~/.workbuddy/skills/

# 或仅复制你需要的某几个
cp -r skills/legal-writing-Luanzhaoan-complaint ~/.workbuddy/skills/
cp -r skills/legal-writing-Luanzhaoan-defense   ~/.workbuddy/skills/
```

重启 / 刷新 WorkBuddy 后即可在对话中通过自然语言触发对应技能
（如「帮我写一份民事起诉状」→ 触发 `complaint`）。

---

## 使用示例

- 「帮我起草一份民事答辩状」 → `defense`
- 「写个仲裁申请书」 → `arbitration`
- 「当事人想申请人身安全保护令」 → `civil-personal-protection`
- 「起草一份买卖合同」 → `contract` / `commerce-contracts-1`

---

## 免责声明

1. 本技能集为方法论提炼，**不替代律师独立专业判断**。
2. 书中引用的法律条文可能已被修正，起草前请核对现行有效法律法规与司法解释。
3. 本作品依 **CC BY-NC-ND 4.0** 授权，**禁止商业性使用、禁止演绎后分发**；
   使用时须署名作者「杨烁」并注明来源书籍《律师文书写作技能与范例》（第四版）。
4. 原书著作权归栾兆安所有，本仓库内容的使用不得侵犯原书权利。
