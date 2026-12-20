<div align="center">

<img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/figures/hero-banner.png" alt="六爻解卦分析 Skill — 开源免费版" width="100%" />

# ☯ 六爻解卦分析 Skill · 文档中心

**专业六爻纳甲筮法 Agent Skill — 可复现排盘 · 严谨十步闭环 · 精装离线 HTML 报告**

<p>
  <img src="https://img.shields.io/badge/Version-v2.0.15--frv-2C4C63?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Python-3.8%2B-3D6B4F?style=flat-square" alt="Python 3.8+" />
  <img src="https://img.shields.io/badge/Intents-10%20%E7%B1%BB%E5%9C%BA%E6%99%AF-9A6929?style=flat-square" alt="10 Intents" />
  <img src="https://img.shields.io/badge/%E7%A6%BB%E7%BA%BF%E7%BB%8F%E5%85%B8-64%E5%8D%A6%20%C2%B7%20384%E7%88%BB%E8%BE%9E-97342B?style=flat-square" alt="64 Hexagrams" />
  <img src="https://img.shields.io/badge/License-%E4%B8%AA%E4%BA%BA%E5%85%8D%E8%B4%B9%20%C2%B7%20%E5%95%86%E4%B8%9A%E6%8E%88%E6%9D%83-5D4D3E?style=flat-square" alt="License" />
</p>

[快速上手](Quick-Start) · [十步工作流](Ten-Step-Workflow) · [排盘 CLI 与熵源](Paipan-CLI-and-Entropy) · [《周易》与报告](Zhouyi-Classics-and-HTML-Report) · [铁律与护栏](Rules-and-Guardrails) · [常见问题](FAQ-and-Troubleshooting)

</div>

---

> [!IMPORTANT]
> 本工具基于传统六爻纳甲筮法提供**趋势分析、视角梳理与风险提示**，**非迷信工具**，不替代医疗、法律、财务等专业意见与个人理性判断。

---

## ✨ 为什么不同于普通“AI 算卦提示词”？

<table>
<tr>
<td width="33%" valign="top">

### 🎯 确定性排盘
- 三币摇卦与四柱交由 Python 确定性计算，**拒绝模型心算**
- 物理熵源经 SP 800-90B 健康检测 → HKDF → HMAC-DRBG
- 支持 `--seed` 复现历史卦例，逐位一致

</td>
<td width="33%" valign="top">

### 🛡️ 强规则闭环
- `0 → 9` 十步流程，**19 条执行铁律 + 16 条核心原则**
- 立币作废（退出码 `3`）、子时不占（退出码 `4`）、孕产合规门禁（退出码 `2`）
- 第八步独立断后校验，严查前后矛盾与应期遗漏

</td>
<td width="33%" valign="top">

### 📜 精装离线交付
- 纯基础 CSS + 本机系统字体（**零 CDN / 零外链**）
- 宣纸矿物设色 + 左侧导览 + 五行五色历表徽章 + 虚线空亡
- 内置 64 卦 / 384 条爻辞，`gua_plain` 切片仅 `874 B`（省 **`98.6%`**）

</td>
</tr>
</table>

---

## 🧭 一眼看懂整体架构

```mermaid
flowchart LR
    U["提问 / 已有卦象"] --> P["scripts/paipan.py<br/>物理熵 / 子时 / 立币 / 四柱"]
    P --> J["paipan_result.json<br/>含 patterns 与 874B gua_plain"]
    J --> W["步骤 1 → 7 推演<br/>用神 · 旺衰 · 动变 · 世应 · 应期"]
    W --> A["步骤 8 独立审查<br/>16 条原则交叉核验"]
    A --> G["scripts/generate_report.py<br/>--validate + 语言闸门"]
    G --> H["liuyao-report.html<br/>单文件离线精装报告"]
```

---

## 🗺️ 文档地图

| 章节 | 你能在这里找到什么 | 推荐读者 |
| --- | --- | --- |
| **[[快速上手\|Quick-Start]]** | 多平台 Agent 安装、`sxtwl` 与纯 Python 回退、5 个自然语言示例、软门禁交互流程、一键自检 | 初次使用者 |
| **[[十步解卦工作流\|Ten-Step-Workflow]]** | 第 `0` 到第 `9` 步逐一拆解（输入 / 产物 / 门禁 / 关键参考文件）、`LIUYAO-INTERNAL` 留痕隔离原理 | 进阶玩家 / 开发者 |
| **[[排盘 CLI 与起卦熵源\|Paipan-CLI-and-Entropy]]** | 全部 CLI 参数表、6 条常用命令配方、`--yao` 编码表、JSON 字段说明、退出码 `0–4` 状态图与熵源实测 | 开发者 / 自动化集成 |
| **[[离线《周易》与 HTML 报告\|Zhouyi-Classics-and-HTML-Report]]** | `64-gua-plain.json` 结构、防上下文膨胀机制、宣纸矿物色板与五行五色规范、`liuyao-data.json` 骨架 | 设计师 / 定制者 |
| **[[核心铁律与护栏\|Rules-and-Guardrails]]** | `TL-01`–`TL-19` 完整铁律速查、`PR-01`–`PR-16` 核心原则、子时不占历法渊源、应期三层结构 | 规则研究者 / 贡献者 |
| **[[常见问题与排障\|FAQ-and-Troubleshooting]]** | Windows UTF-8、离线字体、误拦排查、报错定位、反馈模板与许可协议 | 遇到问题时速查 |

---

## 🎯 支持的 10 类意图（Intent）

| Intent | 主用神 | 辅助用神 | 典型提问关键词 | 重点关注 |
| :---: | :---: | :---: | --- | --- |
| **求财** | 妻财 | 子孙 | 财运、投资、生意、薪资、回款 | 原神生扶与兄弟劫财 |
| **官运** | 官鬼 | 父母、妻财 | 工作、升职、跳槽、面试、考核 | 官印相生与世爻承接 |
| **学业** | 父母 | 官鬼 | 考试、上岸、论文、答辩、学位 | 父母旺衰、文昌与空破 |
| **感情** | 妻财 / 官鬼 | 子孙 | 恋爱、脱单、复合、婚姻、好感 | 世应冲合、桃花与动变 |
| **健康** | 子孙 | 官鬼 | 疾病、身体、手术、康复、作息 | 子孙制鬼与卦支对应部位 |
| **出行** | 世爻 | 应爻（目的地） | 旅行、出差、搬迁、出国 | 驿马、世应与途中阻碍 |
| **失物** | 妻财 | 子孙、父母 | 遗失、找物、被盗、文件去向 | 方位、藏匿层与出伏点 |
| **词讼** | 官鬼 | 世应（双方） | 官司、仲裁、纠纷、合同争议 | 官鬼偏向、父母证据链 |
| **天气** | 官 / 父 / 财 | 子孙（晴好） | 晴雨、雷电、台风、气温转折 | 父母主雨、财/子主晴 |
| **通用** | 世爻 | 应爻 | 其他综合决策与事态走向 | 世应生克与动爻指向 |

---

## ☕ 赞赏支持

<div align="center">

如果这个开源工具对你有帮助，欢迎请作者喝一杯咖啡。

| 支付宝 | 微信支付 | Touch 'n Go |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/alipay.jpg" width="160" alt="支付宝收款码"> | <img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/wechat.jpg" width="160" alt="微信支付收款码"> | <img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/touch-n-go.jpg" width="160" alt="Touch 'n Go 收款码"> |

</div>
