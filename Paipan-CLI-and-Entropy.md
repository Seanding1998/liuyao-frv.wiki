# 排盘 CLI 与起卦熵源

排盘核心位于 `scripts/paipan.py`，支持自动摇卦、手动编码、卦名换算、JSON 导入以及独立的 `64-gua-plain.json` 精确查询。

## 常用命令示例

```bash
# 1. 自动三币摇卦（推荐输出到文件，避免终端编码问题）
python scripts/paipan.py --subject "下个月的工作运势" --intent "官运" -o paipan_result.json

# 2. 按六爻编码手动排盘（6 位 1-4，自下而上：1少阳 2少阴 3老阳动 4老阴动）
python scripts/paipan.py --subject "遗失物品能否找回" --intent "失物" --yao "121314" --manual -o paipan_result.json

# 3. 按卦名 + 动爻位置手动排盘
python scripts/paipan.py --subject "工作升职" --intent "官运" --gua-name "火地晋" --dong-yao "3" -o paipan_result.json

# 4. 按本卦名 + 变卦名手动排盘（自动逐爻取差推导动爻）
python scripts/paipan.py --subject "合同能否签成" --intent "求财" --gua-name "水山蹇" --bian-gua "小过" -o paipan_result.json

# 5. 指定历史时间与随机种子复现同一卦
python scripts/paipan.py --subject "复盘测试" --intent "通用" --year 2026 --month 6 --day 8 --hour 14 --seed 42 -o paipan_result.json

# 6. 独立精准查询本地《周易》卦爻辞切片（无需 --subject）
python scripts/paipan.py --lookup-gua 风地观 水山蹇 --dong 3,6
```

## 参数速查

| 参数 | 说明 |
| --- | --- |
| `--subject` | 所占之事（排盘模式必填；`--lookup-gua` 模式无需填写） |
| `--intent` | `求财 \| 官运 \| 学业 \| 感情 \| 健康 \| 出行 \| 失物 \| 词讼 \| 天气 \| 通用` |
| `--yao` | 6 位 `1–4` 编码（自下而上），指定后跳过摇卦与子时阻断 |
| `--gua-name` | 本卦名（支持八纯卦简称如 `乾`） |
| `--dong-yao` | 动爻位置，逗号分隔（如 `3` 或 `初爻,五爻`）；缺省为静卦 |
| `--bian-gua` | 变卦名（自动取差得动爻，与 `--dong-yao` 互斥） |
| `--manual` | 配合 `--yao` 写入 `mode: "manual"` |
| `--from-json` | 从已有排盘 JSON 导入并标准化输出 |
| `--year / --month / --day / --hour / --minute` | 指定排盘公历时间 |
| `--seed` | 指定伪随机种子，用于可复现的历史卦例重放 |
| `--edge-prob` | 单枚硬币立起概率（默认 `1/6000`；设为 `0` 可关闭立币校验） |
| `--allow-zishi` | 显式放行子时（`23:00–00:59`）自动起卦（仅用于复盘 / 测试） |
| `--lookup-gua` | 按卦名精确查询 `references/64-gua-plain.json`（支持 1 卦 / 双卦 / 多卦，可配 `--dong 3,6`） |
| `-o / --output` | 将 JSON 写入指定文件（推荐） |

## 退出码约定

| 退出码 | 含义 | 处理方式 |
| --- | --- | --- |
| `0` | 排盘或查询成功 | 继续解卦流程 |
| `1` | 参数或计算错误 | 检查报错信息并修正，不留空目录 |
| `2` | 孕产合规门禁拦截 | 停止解卦，温和提示优先咨询医生与专业产检意见 |
| `3` | 立币作废 | 保留作废记录 `paipan_void.json`，提示次日 0 点后再占 |
| `4` | 子时不占阻断 | 保留阻断记录 `paipan_void.json`，劝用户于丑时（`01:00`）后再来 |

## 分层物理熵源（`scripts/entropy.py`）

未使用 `--seed` 时，摇卦通过 `scripts/entropy.py` 分层取熵：
1. **硬件熵**：x86_64 下通过 `RDSEED / RDRAND` 直接取样（纯 Python，无额外二进制依赖）。
2. **操作系统熵**：macOS `SecRandomCopyBytes` / Linux `getrandom` / Windows `BCryptGenRandom`。
3. **系统回退**：`os.urandom`。
4. **计时抖动与环境噪声**：包含内存访问时延抖动；天时仅作 salt 不冒充熵源。

所有熵源经 **SP 800-90B（RCT / APT）健康检测** → **HKDF-SHA256 条件化** → **HMAC-SHA256 计数器模式 + 拒绝采样** 出数，来源元信息写入 `paipan_result.json["entropy"]`。

自检命令：

```bash
python scripts/entropy.py --selftest
```

详细设计与三平台实测数据见仓库内 [`docs/entropy.md`](https://github.com/Seanding1998/liuyao-frv/blob/main/docs/entropy.md)。
