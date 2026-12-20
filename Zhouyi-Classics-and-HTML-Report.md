# 离线《周易》经典库与 HTML 报告

## 1. 离线 64 卦《周易》经典库

仓库内置静态离线文件 `references/64-gua-plain.json`（约 `62.5 KB`），完整收录：
- **64 卦** 经校对的简体《周易》**卦辞**与**大象**
- **384 条** 爻辞（`初` 至 `上`）
- 每卦四字关键词与一句自然意象白话短释

**零运行时联网抓取**，完全离线可用。

## 2. 防上下文膨胀：`gua_plain` 自动切片与 `--lookup-gua`

为避免把 2,000+ 行（`62.5 KB`）全表 JSON 整本读入模型上下文，项目采用两层精准定位机制：

1. **排盘自动附带切片**：`scripts/paipan.py` 在排盘时自动从磁盘抽取本次 `ben`（本卦）、`bian`（变卦）及动爻 `dong_yao_ci`，写入 `paipan_result.json["gua_plain"]`。以「风地观之水山蹇（三/六爻动）」为例，切片仅 **`874` 字节**（减少 **`98.6%`**），且无需额外工具调用。
2. **独立精准查询**：查看旧盘或临时查阅互卦 / 错卦 / 综卦时，使用：

```bash
python scripts/paipan.py --lookup-gua 风地观 水山蹇 --dong 3,6
python scripts/paipan.py --lookup-gua 山地剥
```

> 规则约束：第七步「卦义呼应」**严禁**整文件读取 `references/64-gua-plain.json`，卦义仅作辅助画面与处事节奏参考，不得覆盖六爻纳甲主线。

## 3. 精装 HTML 报告（`scripts/generate_report.py`）

生成的 `liuyao-report.html` 为**单文件自包含网页**，采用**纯基础 CSS + 本机 Windows / macOS 系统字体**（零 CDN、零外部字体、零外链），离线双击即可浏览或打印。

主要视觉与结构特性：
- **宣纸矿物设色**：宣纸底色搭配黛青、藕荷绛、松绿、泥金与朱砂语义分工。
- **左侧粘性阅读导览**：高亮 4 个新手重点板块（定性总览 / 综合断语 / 应期推断 / 六神兽提点）；窄屏自动折叠为顶部导览条。
- **一体化排盘历表栏**：四柱干支 / 月建 / 日辰采用传统**五行五色徽章**（木青、火红、土黄、金白、水黑）；日空 / 月空单独以**虚线镂空徽章**区分。缺失 `meta.ganzhi` 时自动回退读取输出目录同级 `paipan_result.json`。
- **三栏一体卦象盘面**：整合本卦 / 互卦 / 变卦的图、名、上/下卦、短释与《周易》大象 / 卦辞，补齐动爻 `○` / `×` 标记与动爻爻辞参考条，三栏横线严格对齐。
- **8 列等高爻象详表 & 旺相休囚死**：统一单墨色爻条消除冷暖错位错觉，伏神独立同行展示飞伏生克；「旺相休囚死」采用五色圆徽 + 古籍注条。
- **技术留痕折叠**：默认收起「解卦过程全文」与「🔧 技术留痕」区，保证问卦人可读区干净纯粹。

## 4. 生成与校验命令

```bash
# 先校验 JSON Schema、格局/动变一致性、应期分层与对外禁用词
python scripts/generate_report.py -i liuyao-data.json --validate

# 通过后再生成 HTML 报告
python scripts/generate_report.py -i liuyao-data.json -o liuyao-report.html

# 独立复检 HTML 可读区是否残留内部流程词
python scripts/check_report_language.py liuyao-report.html
```

完整 JSON Schema 与字段说明见仓库内 [`references/html-report-guide.md`](https://github.com/Seanding1998/liuyao-frv/blob/main/references/html-report-guide.md)。
