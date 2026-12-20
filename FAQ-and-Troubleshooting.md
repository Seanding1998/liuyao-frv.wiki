# 常见问题与排障

## Q1：Windows PowerShell 下运行脚本报中文编码错误怎么办？

先在当前终端设置 UTF-8 输出编码，再执行脚本：

```powershell
$env:PYTHONIOENCODING='utf-8'
python scripts\test_gua_patterns.py
python scripts\paipan.py --help
python scripts\generate_report.py --help
python scripts\check_release_consistency.py
```

排盘时建议始终配合 `-o paipan_result.json` 直接写文件，避免控制台截断或乱码。

## Q2：没有安装 `sxtwl` 能用吗？

可以。脚本会自动回退到内置纯 Python 农历数据表 `scripts/lunar_data.py`，但仅覆盖 **2026–2086 年**，且节气交界附近可能存在 `±1` 天误差。正式使用强烈建议执行 `pip install sxtwl`。

## Q3：为什么 `23:00–00:59` 自动起卦被拦截了？

这是「子时不占」护栏（退出码 `4`），因为子初/子正换日争议会导致日柱与旬空不确定。请等到丑时（`01:00`）后再自动起卦；如果只是复盘历史卦例或运行测试，可以改用手动排盘参数或显式加上 `--allow-zishi`。

## Q4：HTML 报告离线能正常显示吗？需要联网加载字体吗？

**完全不需要。** 报告采用纯基础 CSS + Windows / macOS 本机系统字体栈，零 CDN、零外链、零外部字体，双击即可在浏览器离线查看或打印为 PDF。

## Q5：为什么不让 Agent 直接读取 `references/64-gua-plain.json`？

该文件包含全部 64 卦与 384 条爻辞（约 `62.5 KB` / 2,052 行），整本读入上下文会浪费大量 token。排盘脚本会自动把本次用到的卦象与动爻爻辞写入 `paipan_result.json["gua_plain"]`（约 `874 B`），需要临时查询其他卦时请调用 `python scripts/paipan.py --lookup-gua <卦名>`。

## Q6：问「生产项目能不能赚钱」会被孕产门禁误拦吗？

不会。「生产」属于多义词，门禁表已专门移除该词，仅拦截怀孕、妊娠、胎儿、分娩、临盆、保胎、宝宝性别等无歧义强特征词。

## Q7：如何反馈 Bug 或建议？

欢迎在 [GitHub Issues](https://github.com/Seanding1998/liuyao-frv/issues) 提交复现步骤、命令输出或截图；如果是排盘相关问题，可附上 `--seed` 或脱敏后的 `paipan_result.json`。

## 许可与支持

- **许可协议**：个人免费 · 商业授权，详见 [LICENSE](https://github.com/Seanding1998/liuyao-frv/blob/main/LICENSE)。
- **使用边界**：六爻为传统决策辅助工具，不替代医疗、法律、财务等专业意见及个人理性判断。
- 如果这个工具帮到了你，欢迎前往 [仓库首页](https://github.com/Seanding1998/liuyao-frv) 请作者喝一杯咖啡 ☕。
