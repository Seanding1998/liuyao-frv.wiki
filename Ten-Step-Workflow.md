# 🔄 十步解卦工作流

`liuyao-frv` 将传统纳甲筮法工程化为严格的 **`0 → 9` 十步闭环**。每一步都定义了**准入条件、参考资料加载源、强制输出块与检查点**，严禁跳步、合并或倒填结论。

![十步法执行流程](https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/figures/flowchart-ten-steps-v2.png)

---

## 1. 全流程可视化

```mermaid
flowchart TD
    S0["第 0 步：自动/手动排盘<br/>paipan.py + gua_plain 切片"] --> S0A["第 0 步附：Intent 路由预读<br/>Tier A 立即加载"]
    S0A --> S1["第 1 步：审题取用神<br/>确定主用神 / 辅用神 / 爻位"]
    S1 --> S2["第 2 步：判定用神旺衰<br/>Tier B · 月建 / 日辰 / 空破墓"]
    S2 --> S3["第 3 步：追踪动变路径<br/>动爻 / 进退神 / 格局十项深断"]
    S3 --> F{"用神是否上卦？"}
    F -- "不现" --> S35["第 3.5 步：伏神与飞神<br/>飞伏生克与出伏条件"]
    F -- "已现" --> S4["第 4 步：分析世应关系<br/>Tier C · 六合六冲 / 刑害"]
    S35 --> S4
    S4 --> S5["第 5 步：六神兽取象<br/>Tier D · 现代基础类象修饰"]
    S5 --> S6["第 6 步：应期推断<br/>main / auxiliary / risk 三层"]
    S6 --> S7["第 7 步：综合断语<br/>Tier E · 定性 + 建议 + 卦义呼应"]
    S7 --> S8["第 8 步：独立断后校验<br/>16 条原则 + 一致性交叉重算"]
    S8 --> S9["第 9 步：生成 HTML 报告<br/>--validate + 语言闸门 + 技术留痕折叠"]
```

---

## 2. 逐步骤详解

| 步骤 | 名称 | 核心动作与判据 | 关键产出 | 核心参考文件 |
| :---: | --- | --- | --- | --- |
| **0** | 自动排盘 | 孕产前置拦截 → 子时不占检查 → 立币校验 → 三币摇卦或卦名换算 → 四柱 / 旬空 / 伏神 / `patterns` / `gua_plain` | `paipan_result.json`、`步骤0-自动排盘.md` | `paipan.py`、`entropy.py`、`zishi-buzhan.md` |
| **0附** | 路由预读 | 按 `intent` 确定 Tier A→E 渐进加载清单（跨 intent 取并集） | 写入步骤 0 附注 | `SKILL.md` 路由表 |
| **1** | 审题取用神 | 锁定主用神、辅助用神、多现取法与位置 | `步骤1-审题取用神.md` | `liuqin-liushen-leixiang.md` |
| **2** | 用神旺衰 | 遵循「日月如天」，先判月建旺相休囚死，再看日辰生克冲合、空亡虚实、月破与入墓 | `步骤2-用神旺衰.md` | `wuxing-shengke.md` |
| **3** | 动变路径 | 追踪每个动爻生克方向、回头生克、化进/化退/化空/化破/化墓/化绝，对 JSON `patterns` 逐项做十项深断 | `步骤3-动变路径.md` | `dong-bian-fa-ze.md`、`di-zhi-relations.md`、`te-shu-ge-ju.md` |
| **3.5** | 伏神旁注 | 仅在用神不上卦时触发（或需补充伏藏关键爻）：定飞伏生克、判飞空「伏居空地，事不待冲」 | `步骤3附-伏神旁注.md` | `fushi-riyue-guashen.md` |
| **4** | 世应关系 | 分析世爻（问卦人）与应爻（对方/环境）旺衰、生克、冲合、刑害及与用神的关系 | `步骤4-世应关系.md` | `di-zhi-relations.md`、`jie-gua-xiang-jie.md` |
| **5** | 六神兽取象 | **仅作修饰层，严禁逆转吉凶**；结合精炼现代基础类象为用神、动爻补充画面与心理提示 | `步骤5-六神兽取象.md` | `64-gua.md`、`bagua-leixiang.md`、`shier-dizhi-leixiang.md`、`liuqin-liushen-leixiang.md` |
| **6** | 应期推断 | 区分旺衰判空亡（旺空出旬即实、休空填实+冲空），输出结构化三层：`main` / `auxiliary` / `risk` | `步骤6-应期推断.md` | `yingqi-faze.md` |
| **7** | 综合断语 | 汇总特殊格局权重、主线吉凶、趋势推演、具体行动建议及 ≤2 句《周易》卦义呼应（直读 `gua_plain`） | `步骤7-综合断语.md` | `jie-gua-xiang-jie.md`、`paipan_result.json["gua_plain"]` |
| **8** | 独立审查 | 以独立视角重算五行生克方向、核查 8 条一致性与 16 条核心原则、复核 references 摘录是否真实引用 | `步骤8-断后校验.md` | `jie-gua-xiang-jie.md` 第八节、`rule-index.md` |
| **9** | HTML 报告 | 从步骤 md 组装 `liuyao-data.json` → `--validate` → 生成报告 → `check_report_language.py` 复检 | `liuyao-data.json`、`liuyao-report.html` | `html-report-guide.md`、`generate_report.py` |

---

## 3. 「内部留痕」与「对外人话」双通道机制

为了既保留完整审计证据，又让问卦人看到干净易读的报告，所有步骤 `.md` 文件遵循 **`LIUYAO-INTERNAL` 分隔区**：

```markdown
<!-- LIUYAO-INTERNAL:BEGIN -->
- 本步已加载参考资料与关键句摘录
- 门禁与检查点自检记录
- 第八步独立审查问题与修正记录
<!-- LIUYAO-INTERNAL:END -->
```

```mermaid
flowchart LR
    MD["步骤 0–8 .md 原稿"] --> SPLIT{"generate_report.py 解析"}
    SPLIT -- "分隔区之外（纯卦理与人话）" --> BODY["报告正文 + 「解卦过程全文」附录"]
    SPLIT -- "分隔区之内（内部留痕）" --> FOLD["默认收起的「🔧 技术留痕」区"]
    BODY --> GATE["INTERNAL_TOKEN_RE 扫描<br/>命中即 --validate 报错阻断"]
```

> [!IMPORTANT]
> 交付给问卦人的可读区严禁出现 `Tier`、门禁、落盘、审查编号、`.md` 文件名、JSON 字段名或内部版本号。详细规范见 [[核心铁律与护栏|Rules-and-Guardrails]]。
