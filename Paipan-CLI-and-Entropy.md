# 🎲 排盘 CLI 与起卦熵源

`scripts/paipan.py` 是整个工作流的确定性算力底座，负责**三币摇卦 / 手动换算、立币与子时护栏、孕产拦截、四柱与旬空、六亲伏神、特殊格局检测（`patterns`）以及 `gua_plain` 离线经典切片**。

---

## 1. 常用命令配方

```bash
# ① 自动三币摇卦（推荐加 -o 输出文件，避免 Windows 终端编码问题）
python scripts/paipan.py --subject "下个月的工作运势" --intent "官运" -o paipan_result.json

# ② 按六爻编码手动排盘（6 位 1-4，自下而上：初爻 → 上爻）
python scripts/paipan.py --subject "遗失物品能否找回" --intent "失物" --yao "121314" --manual -o paipan_result.json

# ③ 按本卦名 + 动爻位置手动排盘（缺省 --dong-yao 即为静卦）
python scripts/paipan.py --subject "工作升职" --intent "官运" --gua-name "火地晋" --dong-yao "3" -o paipan_result.json

# ④ 按本卦名 + 变卦名手动排盘（自动逐爻取差得出动爻）
python scripts/paipan.py --subject "合同能否签成" --intent "求财" --gua-name "水山蹇" --bian-gua "小过" -o paipan_result.json

# ⑤ 固定历史时间 + 随机种子可复现重放（逐位一致）
python scripts/paipan.py --subject "复盘测试" --intent "通用" --year 2026 --month 6 --day 8 --hour 14 --seed 42 -o paipan_result.json

# ⑥ 独立只读查询《周易》卦爻辞切片（无需 --subject）
python scripts/paipan.py --lookup-gua 风地观 水山蹇 --dong 3,6
python scripts/paipan.py --lookup-gua 山地剥
```

---

## 2. 完整参数速查表

| 参数 | 类型 / 取值 | 默认值 | 说明与约束 |
| --- | --- | --- | --- |
| `--subject` | string | **必填** | 所占之事（`--lookup-gua` 模式无需填写） |
| `--intent` | enum | `通用` | `求财 \| 官运 \| 学业 \| 感情 \| 健康 \| 出行 \| 失物 \| 词讼 \| 天气 \| 通用` |
| `--yao` | 6 位 `1–4` | `None` | 手动六爻编码（自下而上）；指定后跳过摇卦、立币与子时阻断 |
| `--gua-name` | string | `None` | 本卦名（支持八纯卦简称如 `乾`） |
| `--dong-yao` | string | `None` | 动爻位置，逗号分隔（如 `3` 或 `初爻,五爻`）；缺省为静卦 |
| `--bian-gua` | string | `None` | 变卦名（必须搭配 `--gua-name`，**与 `--dong-yao` 互斥**） |
| `--manual` | flag | `False` | 配合 `--yao` 在输出 JSON 标记 `"mode": "manual"` |
| `--from-json` | path | `None` | 导入已有排盘 JSON 并做标准化校验输出 |
| `--year/--month/--day/--hour/--minute` | int | 当前时间 | 显式指定公历排盘时间 |
| `--seed` | int | `None` | 指定伪随机种子以复现历史卦例（走 `random.Random(seed)`） |
| `--edge-prob` | float `[0,1]` | `1/6000` | 单枚硬币立起概率；设 `0` 可关闭立币作废校验 |
| `--allow-zishi` | flag | `False` | 显式放行子时（`23:00–00:59`）自动起卦（仅复盘/测试） |
| `--lookup-gua` | `1+` 卦名 | `None` | 独立精准查询 `references/64-gua-plain.json`（可选配 `--dong 3,6`） |
| `-o, --output` | path | stdout | 输出 JSON 到文件（推荐） |

### `--yao` 六爻编码速查（自下而上）

| 编码 | 名称 | 阴阳 | 是否发动 | 三币结果 | 盘面符号 |
| :---: | :---: | :---: | :---: | --- | :---: |
| `1` | 少阳 | 阳 `———` | 静 | 1 背 2 字 | — |
| `2` | 少阴 | 阴 `— —` | 静 | 2 背 1 字 | — |
| `3` | 老阳 | 阳 `———` | **动** → 变阴 | 3 背 | `○` |
| `4` | 老阴 | 阴 `— —` | **动** → 变阳 | 3 字 | `×` |

---

## 3. 退出码状态机

```mermaid
stateDiagram-v2
    [*] --> 输入校验
    输入校验 --> 退出码2_孕产拦截: 命中强特征词
    输入校验 --> 退出码4_子时阻断: 自动起卦且 23:00-00:59
    输入校验 --> 摇卦或定卦: 正常时段 / 手动排盘 / --allow-zishi
    摇卦或定卦 --> 退出码3_立币作废: 任一硬币立起
    摇卦或定卦 --> 退出码1_异常: 参数/年份越界等错误
    摇卦或定卦 --> 退出码0_成功: 写出 paipan_result.json
```

| 退出码 | 含义 | 标准处置 |
| :---: | --- | --- |
| **`0`** | 成功 | 产出 `paipan_result.json`，继续解卦或读取查询结果 |
| **`1`** | 参数 / 计算错误 | 检查 stderr 提示修正，不留空目录 |
| **`2`** | 孕产合规门禁拦截 | 停止解卦，不建目录，温和提示就医与产检 |
| **`3`** | 立币作废 | 保留作废记录 `paipan_void.json`，提示次日 0 点后再占 |
| **`4`** | 子时不占硬阻断 | 保留阻断记录 `paipan_void.json`，劝用户于丑时（`01:00`）后再来 |

---

## 4. `paipan_result.json` 核心结构一览

| 顶层字段 | 类型 | 说明 |
| --- | --- | --- |
| `date` / `lunar` | object / string | 公历时间与农历日期（如 `丙午年十一月十二`） |
| `ganzhi` | object | 四柱干支 `{"year","month","day","hour"}`（报告历表栏与回退数据源） |
| `month_branch` / `ri_chen` | string | 月建与日辰地支 |
| `kong_wang` / `yue_xunkong` | string[] | **分开存放**：日柱旬空与月柱旬空 |
| `ben_gua` / `bian_gua` | string | 纯卦名（不含宫位前缀，宫位另见 `*_gong`） |
| `guastr` / `bguastr` / `ygua` | string | 6 位卦码与原始摇卦编码 |
| `lines` | object[] | 六爻详表（`pos`、`di_zhi`、`wu_xing`、`liu_qin`、`shi_ying`、`dong`、`bian_yao`、`liu_shou`、`fu_shen`、`kong_wang`、`ben_yin_yang`、`shensha`） |
| `patterns` | object | 权威自动检测格局（六合/六冲/三合/三会/伏吟/反吟/游魂/归魂/独发/独静等） |
| **`gua_plain`** | object | **自动抽取的精简《周易》切片**（仅 `ben`、`bian` 与 `dong_yao_ci`，约 `874 B`） |
| `seed` / `entropy` | int / object | 复现种子或物理熵源溯源信息 |

---

## 5. 分层物理熵源（`scripts/entropy.py`）

未指定 `--seed` 时，摇卦严格走 **物理熵 → 健康检测 → 条件化 → DRBG**：

```mermaid
flowchart TB
    L1["L1 硬件熵：x86_64 RDSEED / RDRAND<br/>（Apple Silicon 主动关闭，防 Rosetta 误判）"] --> POOL["Entropy Pool"]
    L2["L2 平台熵：Win BCryptGenRandom / macOS SecRandomCopyBytes / Linux getrandom(2)"] --> POOL
    L3["L3 系统回退：os.urandom"] --> POOL
    L4["L4 计时抖动：perf_counter_ns 差分 + 内存访问时延<br/>（低 6 位最小熵 0.588 → 1.749 bit/样本）"] --> POOL
    POOL --> HD["SP 800-90B 健康检测（RCT / APT）"]
    HD --> HKDF["HKDF-SHA256 条件化（256-bit 种子）<br/>天时仅作 salt，不冒充熵源"]
    HKDF --> DRBG["HMAC-SHA256 计数器模式 + 拒绝采样出数"]
```

| 平台 | L1 `RDSEED/RDRAND` | L2 平台熵首选 | L4 抖动实测 |
| --- | :---: | --- | --- |
| **Windows (x86_64)** | ✅ 纯 Python 机器码执行 | `BCryptGenRandom` | ≈ `1.75 bit/样本`（合并内存访问时延） |
| **Linux (x86_64)** | ✅ 纯 Python 机器码执行 | `getrandom(2)` → `getentropy(3)` → `/dev/hwrng` | ≈ `1.75 bit/样本` |
| **macOS (Apple Silicon)** | ❌ 主动关闭（无此指令，且内核 TRNG 足够） | `SecRandomCopyBytes` → `getentropy` → `arc4random_buf` | ≈ `1.75 bit/样本` |

> [!TIP]
> 运行 `python scripts/entropy.py --selftest` 即可查看本机真实启用的熵源层级与健康检测状态。完整设计与实测评估见仓库内 [`docs/entropy.md`](https://github.com/Seanding1998/liuyao-frv/blob/main/docs/entropy.md)。
