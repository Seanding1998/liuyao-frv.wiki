# 🚀 快速上手

从安装到产出第一份精装 HTML 卦象报告，全程只需 **3 分钟**。

---

## 1. 环境准备

| 依赖 | 是否必需 | 说明 |
| --- | :---: | --- |
| **Python 3.8+** | ✅ 必需 | 推荐 Python 3.10+，Windows 请确保 `python` 在 `PATH` 中 |
| **`sxtwl`** | ⭐ 强烈推荐 | 精确节气与农历计算，支持全年份（`pip install sxtwl`） |
| 外部字体 / CDN / 网络 | ❌ 不需要 | 生成的 HTML 报告纯基础 CSS + 系统字体，完全离线运行 |

> [!TIP]
> 未安装 `sxtwl` 时，`paipan.py` 会自动回退到内置纯 Python 农历查找表 `scripts/lunar_data.py`，覆盖 **2026–2086 年**，但节气交界附近可能存在 `±1` 天误差。正式使用建议执行：
> ```bash
> pip install sxtwl
> ```

---

## 2. 安装到 Agent 环境

按你使用的 Agent 客户端选择对应目录克隆仓库：

```bash
# Codex
git clone https://github.com/Seanding1998/liuyao-frv.git ~/.codex/skills/liuyao-divination

# Claude Code
git clone https://github.com/Seanding1998/liuyao-frv.git ~/.claude/skills/liuyao

# 通用 / Antigravity（Windows PowerShell 示例）
git clone https://github.com/Seanding1998/liuyao-frv.git "$HOME\.agents\skills\liuyao"
```

---

## 3. 安装后一键自检

```powershell
# Windows PowerShell（先设 UTF-8 避免中文控制台报错）
$env:PYTHONIOENCODING='utf-8'
python scripts\test_gua_patterns.py
python scripts\entropy.py --selftest
python scripts\check_release_consistency.py
```

```bash
# macOS / Linux
python3 scripts/test_gua_patterns.py
python3 scripts/entropy.py --selftest
python3 scripts/check_release_consistency.py
```

看到 `✅ 全部 14 类测试通过` 与 `Release consistency passed` 即表示环境就绪。

---

## 4. 两种使用方式

### 方式一：自动摇卦（什么都不用准备）

直接用自然语言提问即可触发完整工作流：

- *「下个月跳槽去新公司合适吗？」*（官运）
- *「我钥匙找不到了，能帮我看看大概在哪吗？」*（失物）
- *「这次合作项目半年内能顺利回款吗？」*（求财）
- *「最近睡眠差、头疼老反复，看看身体恢复趋势。」*（健康）
- *「对方现在对我有没有进一步发展的好感？」*（感情）

### 方式二：一句话手动排盘（已有卦象时）

不需要重摇，把**卦名 + 动爻（或变卦名）+ 起卦日期**混在一句话里发给 Agent：

- *「火地晋，下个月工作升职调动有戏吗？动爻是三爻，2026年7月18日」*
- *「水山蹇变小过卦，问这次出差谈的合同能不能签下来」*
- *「雷水解，静卦无动爻，看看我身体恢复得怎么样」*

> [!NOTE]
> 报变卦名时，底层脚本会对本卦与变卦逐爻取差自动推导动爻，**不靠模型人工比爻**，从源头杜绝错位。

---

## 5. 按需反问（软门禁）如何工作？

大多数问题会**直接排盘、不打断对话**；仅在两种场景下先简短确认一次：

```mermaid
flowchart TD
    Q["收到用户提问"] --> G0{"命中孕产门禁？"}
    G0 -- "是" --> STOP["停止排盘 · 温和提示就医"]
    G0 -- "否" --> G1{"长周期问题且未指定时间？"}
    G1 -- "是" --> ASK1["确认时间窗口<br/>三个月 / 一年内 / 长期"]
    G1 -- "否" --> G2{"意图跨类且指向不明？"}
    ASK1 --> G2
    G2 -- "是" --> ASK2["回读 intent 与主用神<br/>请用户一句话确认"]
    G2 -- "否" --> RUN["直接执行排盘 → 十步推演 → HTML 报告"]
    ASK2 --> RUN
```

---

## 6. 输出目录长什么样？

每次排盘与解卦完成后，会在本地生成独立的卦例文件夹（默认优先桌面，如 `26.12.20-风地观之水山蹇-好感/`），包含完整可追溯产物：

```text
26.12.20-风地观之水山蹇-好感/
├── paipan_result.json         # 结构化卦象、四柱、旬空、神煞、patterns 与 gua_plain 切片
├── 步骤0-自动排盘.md
├── 步骤1-审题取用神.md
├── 步骤2-用神旺衰.md
├── 步骤3-动变路径.md
├── 步骤3附-伏神旁注.md         # 用神不现时条件生成
├── 步骤4-世应关系.md
├── 步骤5-六神兽取象.md
├── 步骤6-应期推断.md
├── 步骤7-综合断语.md
├── 步骤8-断后校验.md
├── liuyao-data.json           # 报告组装数据（经 --validate 校验）
└── liuyao-report.html         # 可直接双击离线打开或打印的精装报告
```

> [!TIP]
> 继续了解底层机制：[[十步解卦工作流|Ten-Step-Workflow]] · [[排盘 CLI 与起卦熵源|Paipan-CLI-and-Entropy]] · [[离线《周易》与 HTML 报告|Zhouyi-Classics-and-HTML-Report]]
