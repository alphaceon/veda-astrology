vedic-jyotish

**印度吠陀占星（Jyotish / Vedic Astrology）排盘与解读**

根据出生日期、时间、地点排出恒星黄道（Lahiri）本命盘，输出上升、九曜落宫度分、二十七星宿、十二宫与宫主、十六分盘（D1–D60）、Vimshottari 大运／中运时间轴、八分盘（BAV/SAV）、特殊上升 BL/HL/GL、Arudha、瑜伽（Yoga）判定、行运（Gochara）与人生解读报告。

当用户需要算印度星盘、吠陀星盘、Jyotish chart、Kundli、看星宿（Nakshatra）、看大运（Dasha）与流年，或询问性格／事业／婚姻／财富／健康解读，或要求生成可交互排盘网页与星盘解读报告时使用。

本技能由 P.V.R. Narasimha Rao《Vedic Astrology: An Integrated Approach》与 M.N. Kedar《Predictive Astrology》两书提炼而成。技法出处见 `references/08_source_map.md`。

---

## 交付内容

用户要求「排盘／看盘／解读」时，提供以下两件东西：

1. **星盘解读报告**（Markdown 或在线文档）  
   采用十三节结构，详见 `references/07_report_writing.md`。

2. **交互式排盘网页**（`assets/chart_app.html`）  
   单文件、离线可用，用户可反复修改出生资料自行出盘。  
   - 用户只说「帮我算一下」时，可只给报告。  
   - 用户说「要能自己输入」或「做个界面」时，必须提供网页。

---

## 工作流

### 第 1 步：收集出生资料（缺一不可）

- 出生日期（公历，年月日）
- 出生时间（时:分，尽量到分；必须确认是当地标准时间，并注明是否夏令时）
- 出生地点（城市即可；若无则询问经纬度）

**注意**：
- 缺失信息必须追问，不可用「中午 12:00」默认后当作精确盘解读。
- 若用户只能提供日期，需明确声明：「只能看月亮星座与年运，上升与宫位不可用」。

### 第 2 步：排盘（Python 引擎，权威路径）

```bash
python3 scripts/vedic_core.py --date 1990-05-15 --time 14:30 \
  --lat 31.2304 --lon 121.4737 --tz 8 --place 上海 \
  --asof 2026-12-25 --json /tmp/chart.json
```

**参数说明**：

| 参数 | 说明 |
|------|------|
| `--date` | YYYY-MM-DD |
| `--time` | HH:MM 或 HH:MM:SS（当地时） |
| `--lat` `--lon` | 十进制度（东经、北纬为正） |
| `--tz` | 当地时区偏移小时（中国 +8） |
| `--place` | 地名，仅用于输出标注 |
| `--asof` | 流年参考日，缺省为今天；算未来某年运势时传入该年日期 |
| `--json` | 另存文件路径；不加则直接打印到标准输出 |

**依赖**：`pyswisseph`（缺失时先执行 `pip install pyswisseph`）。若安装失败，可改用 `assets/chart_app.html` 在浏览器出盘，结果与引擎一致到角秒级。

**输出顶层字段**：
- `meta`（含 ayanamsa、日出日落）
- `ascendant`
- `planets`（九曜，含 dignity／combust／retro／varga 十六分盘）
- `houses`（1–12，含 lord／occupants／lord_house）
- `panchanga`
- `vimshottari`（含 antardashas）
- `current_dasha`
- `vargas`（D1–D60 各自上升与行星落宫）
- `ashtakavarga`（BAV／SAV，数组按星座序：第 0 项＝白羊…第 11 项＝双鱼）
- `special_lagnas`（BL/HL/GL）
- `arudha`
- `yogas`（名称＋依据＋强弱）
- `strength`（相对强度）
- `transits`（行运星落宫及其对月亮／上升之宫位）

**排盘自检（每次必做）**：SAV 十二宫合计必须等于 **337**。若不等，则八分盘表或宫序有误，不得据此解读。

### 第 3 步：按需读取技法文档

不要一次读完所有 references，按报告章节取用：

| 要写的内容 | 对应文档 |
|-----------|----------|
| 星曜／星座／星宿／宫位的基本性质与 karakatwa | `references/01_foundations.md` |
| 定盘、定主、定力、判吉凶、各上升关键行星、Yogakāraka／Badhāka／Māraka | `references/02_judgement_method.md` |
| 格局（Yoga）判定与应验、破格 | `references/03_yogas.md` |
| 大运／中运的算法核对与「某年发生什么」 | `references/04_dashas.md` |
| 分盘（婚姻看 D9、事业看 D10…）、力量、八分盘点数、生时校正 | `references/05_vargas_strength.md` |
| 行运（土星、木星、罗计）、Sade Sati、寿元与 Māraka | `references/06_transits_longevity.md` |
| 报告结构、字数、断语句式、伦理红线、交付前自检 | `references/07_report_writing.md` |
| 某条规矩出自哪本书哪一章 | `references/08_source_map.md` |

### 第 4 步：写报告

严格按 `references/07_report_writing.md` 的十三节结构与句式分级撰写。

**三条硬约束**：
1. 每句断语必须含具体锚点（宫／星／度数／年份），无锚点的句子删掉。
2. 吉凶并置：报吉格必报其破格条件，报凶格必报其解。
3. 涉健康、寿限、灾祸只写「宜留意之方向＋可采取的措施」，绝不写时间点、病名、死因。

### 第 5 步：交付交互网页

`assets/chart_app.html` 是自包含单文件（内置天文引擎、城市库、南北印度盘、九曜表、宫位与 SAV 表、大运时间轴、瑜伽卡、自动解读），可直接交付或发布为在线页面。

- 需要在线链接时，先按 html 技能流程发布，再交付链接。
- 需要修改界面时，改 `scripts/app_src/` 下的模块，再运行：
  ```bash
  python3 scripts/build_app.py
  ```
  重新生成 `assets/chart_app.html`，**不要直接编辑打包产物**。

界面自带解读为「规则式初稿」，深度报告仍以 Python 引擎数据＋判读为准。

---

## 精度与已知边界

- **黄道**：恒星黄道 Lahiri（Chitrapakṣa）；罗睺使用平交点（Mean Node）。
- **与 Swiss Ephemeris 对照**：九曜 < 60″，上升 < 30″，分盘与 SAV 完全一致。
- **未实现、不得据此断言**：
  - Nābhasa 32 格全判
  - Shadbala 精算（输出为相对强度）
  - Kālachakra 等 Daśā 变体
  - 寿限具体年限
- **生时误差 > 10 分钟**，或上升距宫界 < 4 分钟：必须在报告中声明「上升存疑」，只作趋势判断。

---

## 常见错误

| 错误做法 | 后果 |
|---------|------|
| 用回归黄道（Tropical）排盘再套星宿 | 全部错位约 24° |
| 首运按满年计，未按月亮在该宿已行的比例折算 | 时间轴整体偏移数年 |
| 只看 D1 断婚姻／事业 | 婚姻必看 D9、事业必看 D10、子女必看 D7 |
| 见凶星即断凶 | 同一颗星在不同上升下角色完全相反，须先定宫主身份 |
| 把「规则式自动解读」当作终稿交付 | 它只是初稿，须按十三节重写并加锚点 |

---

## 文件结构

```
vedic-jyotish/
├── SKILL.md
├── scripts/
│   ├── vedic_core.py      # 排盘引擎（pyswisseph）
│   ├── build_app.py       # 把 app_src 打包成单文件 HTML
│   └── app_src/           # 网页源码模块
│       （astro / jscorr / app_core / app_chart / app_report / app_ui / template）
├── assets/
│   └── chart_app.html     # 交互式排盘网页（自包含，可直接交付）
└── references/            # 01–08 技法文档
```

---

## 许可证

本项目仅供学习与研究使用。请理性对待占星结果，切勿过度依赖。
