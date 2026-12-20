# 快速上手

## 1. 环境要求

- **Python 3.8+**
- **推荐安装 `sxtwl`**（精确节气计算，支持全年份）：

```bash
pip install sxtwl
```

> 未安装 `sxtwl` 时，排盘脚本会自动回退到内置纯 Python 四柱查找表（`scripts/lunar_data.py`），仅支持 **2026–2086 年**，节气交界处可能存在 `±1` 天误差。

## 2. 安装 Skill

将仓库克隆到你的 Agent Skills 目录即可（以 Codex / Claude Code 为例）：

```bash
git clone https://github.com/Seanding1998/liuyao-frv.git ~/.codex/skills/liuyao-divination
```

## 3. 两种使用方式

### 方式一：自动摇卦（推荐）

直接向 Agent 提问即可触发全流程：

> 「我戒指找不到了，能帮我看看在哪吗？」
> 「下个月换工作去新公司合适吗？」

Agent 会判定意图并按顺序执行：**三币摇卦 → 四柱排盘 → 十步推演 → 独立审查 → 生成精装 HTML 报告**。

**按需反问（软门禁）**：仅在以下两种情况下会先简短确认一句，其余情况直接排盘：
1. **长周期问题且未指定时间**：如「以后事业怎么样」，会先确认你想看三个月 / 一年内 / 长期不限。
2. **意图跨类且指向不清**：会先回读意图类别与主用神供你确认或修正。

### 方式二：一句话手动排盘

已有卦象时无需重摇，把**卦名 + 动爻位置（或变卦名）+ 日期时间**直接说出来即可：

> 「火地晋，下个月工作升职调动有戏吗？动爻是三爻，2026年7月18日」
> 「水山蹇变小过卦，问这次合同能不能签下来」
> 「雷水解，静卦无动爻，看看我身体恢复得怎么样」

底层由 `scripts/paipan.py` 的 `--gua-name` 搭配 `--dong-yao` 或 `--bian-gua` 确定性换算（报变卦名时自动逐爻取差推导动爻，不靠人工比爻）。

## 4. 一键自检（可选）

安装完成后，推荐跑一遍自检确认环境正常（Windows PowerShell 示例）：

```powershell
$env:PYTHONIOENCODING='utf-8'
python scripts\test_gua_patterns.py
python scripts\entropy.py --selftest
python scripts\check_release_consistency.py
```

接下来可以继续阅读：[[十步解卦工作流|Ten-Step-Workflow]] 或 [[排盘 CLI 与起卦熵源|Paipan-CLI-and-Entropy]]。
