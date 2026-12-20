# ❓ 常见问题与排障

按主题分类整理，点击问题即可展开详情。

---

## 🛠️ 安装与环境

<details open>
<summary><b>Q1：Windows PowerShell 下脚本输出中文乱码或报编码错误怎么办？</b></summary>

先在当前终端设置 UTF-8 编码，再运行命令：

```powershell
$env:PYTHONIOENCODING='utf-8'
python scripts\test_gua_patterns.py
python scripts\paipan.py --help
python scripts\generate_report.py --help
python scripts\check_release_consistency.py
```

排盘时建议始终使用 `-o paipan_result.json` 直接写文件，避开控制台编码限制。

</details>

<details>
<summary><b>Q2：没装 <code>sxtwl</code> 可以直接用吗？</b></summary>

可以。脚本会自动回退至内置纯 Python 农历查找表（`scripts/lunar_data.py`），但仅覆盖 **2026–2086 年**，节气交界附近可能存在 `±1` 天误差。正式使用强烈建议执行 `pip install sxtwl`。

</details>

<details>
<summary><b>Q3：如何确认本机物理熵源工作正常？</b></summary>

运行自检命令：

```bash
python scripts/entropy.py --selftest
```

会输出当前平台实际启用的熵源层级（如 Windows 下 `RDSEED` + `BCryptGenRandom` + 计时抖动）及 SP 800-90B 健康检测状态。

</details>

---

## 🎲 排盘与护栏

<details>
<summary><b>Q4：为什么 <code>23:00–00:59</code> 自动起卦被拒绝（退出码 <code>4</code>）？</b></summary>

这是「子时不占」护栏（`TL-19`）。子初（`23:00`）与子正（`00:00`）换日争议会导致日柱与旬空不确定，因此自动起卦会在 `23:00–00:59` 统一阻断并劝你等到丑时（`01:00`）后再占。若仅用于**复盘历史卦例或测试**，改用手动参数（`--yao` / `--gua-name`）或显式加上 `--allow-zishi` 即可。

</details>

<details>
<summary><b>Q5：问「这个生产项目能不能赚钱」会被孕产门禁误拦吗？</b></summary>

不会。门禁词表已专门移除多义词「生产」，仅对怀孕、妊娠、胎儿、分娩、临盆、保胎、宝宝性别等无歧义强特征词生效。

</details>

<details>
<summary><b>Q6：出现「立币作废」（退出码 <code>3</code>）怎么办？</b></summary>

保留脚本写出的 `paipan_void.json` 作废记录，**不要**当场重摇，建议次日 0 点后再占。测试自动化流程时如需关闭立币概率，可显式传 `--edge-prob 0`。

</details>

---

## 📜 报告与上下文

<details>
<summary><b>Q7：生成的 HTML 报告需要联网加载字体吗？能直接发给别人吗？</b></summary>

**完全不需要联网。** 报告是单文件自包含 HTML，使用纯基础 CSS 与 Windows / macOS 本机系统字体（零 CDN、零外部字体、零外链），直接发给别人双击即可在浏览器打开或打印为 PDF。

</details>

<details>
<summary><b>Q8：为什么禁止 Agent 直接读取 <code>references/64-gua-plain.json</code>？</b></summary>

全量文件包含 64 卦与 384 条爻辞（`62,537` 字节 / `2,052` 行），整本读入会白白浪费大量上下文。`paipan.py` 已在排盘时自动把本次用到的 `ben` / `bian` 与动爻 `dong_yao_ci` 写入 `paipan_result.json["gua_plain"]`（仅 `874` 字节，省 **`98.6%`**）；临时查看其他卦请用：

```bash
python scripts/paipan.py --lookup-gua 山地剥
```

</details>

<details>
<summary><b>Q9：<code>--validate</code> 报可读区含内部流程词怎么修？</b></summary>

把触发报告提示的内部留痕（参考资料摘录、门禁说明、审查编号、修正记录等）用以下分隔标签包起来，生成器会自动把它们折叠进默认收起的「🔧 技术留痕」区：

```markdown
<!-- LIUYAO-INTERNAL:BEGIN -->
...内部留痕内容...
<!-- LIUYAO-INTERNAL:END -->
```

</details>

---

## 🤝 反馈、许可与支持

- **提交 Bug / 建议**：前往 [GitHub Issues](https://github.com/Seanding1998/liuyao-frv/issues)，建议附上复现命令、退出码、报错输出或脱敏后的 `paipan_result.json`（含 `--seed` 更佳）。
- **许可协议**：个人免费 · 商业授权，详见 [LICENSE](https://github.com/Seanding1998/liuyao-frv/blob/main/LICENSE)。
- **使用边界**：六爻为传统决策辅助框架，不替代专业医疗、法律、财务意见与个人理性判断。

<div align="center">

**如果这个工具帮到了你，欢迎请作者喝一杯咖啡 ☕**

| 支付宝 | 微信支付 | Touch 'n Go |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/alipay.jpg" width="160" alt="支付宝收款码"> | <img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/wechat.jpg" width="160" alt="微信支付收款码"> | <img src="https://raw.githubusercontent.com/Seanding1998/liuyao-frv/main/docs/touch-n-go.jpg" width="160" alt="Touch 'n Go 收款码"> |

</div>
