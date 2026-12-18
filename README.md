# Data2Poster

**Build a one-page academic poster from measurements and lab notes, without first writing a paper.**

[中文说明](README.zh-CN.md) · [Input fields and plot choices](references/brief.md) · [CLI walkthrough](docs/walkthrough.md) · [Release checklist](docs/publishing.md)

![Example poster from 150 archived Iris observations, showing a scatter plot of sepal dimensions and a distribution of sepal width.](docs/gallery/iris.png)

*Real-data example: 150 archived Iris observations, not a new experiment. Each record is a plant. Overlapping points can occupy the same position. Mean sepal width: 3.057 cm; this pooled mean does not describe a relationship within any one species.* [Data and attribution](examples/iris/notes.md)

## What you get

Read-only inventory with file hashes → explicit research brief → row-level inclusion log and statistics → reproducible charts → three distinct full-page layouts → **print PDF, editable-text PowerPoint, offline HTML and PNG**. The poster is the end product; the output folder also records how each reported number or quoted passage was obtained. Default English copy follows British usage. Chinese is supported.

## Try it in a local project

Requires Python 3.11+ (3.11 and 3.12 are the target versions). Run from the repository root. The first install can contact your package index. Poster generation uses no hosted model, API key or internet service.

**Windows PowerShell** (replace 3.12 with 3.11 if needed):
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install .
.\.venv\Scripts\python.exe -m data2poster inspect examples/iris work/inventory-01
.\.venv\Scripts\python.exe -m data2poster build examples/iris work/iris-01 --brief examples/brief.iris.json
```

**Linux / macOS**:
```sh
python3 -m venv .venv
.venv/bin/python -m pip install .
.venv/bin/data2poster inspect examples/iris work/inventory-01
.venv/bin/data2poster build examples/iris work/iris-01 --brief examples/brief.iris.json
```

Open `work/iris-01/final/poster.pdf`. For an experiment of your own, copy an example brief, check the units and verify its source-line references. **Each output directory must be new and outside the input**; change the suffix on your next run. Source-checkout compatibility command: `python scripts/cli.py --help`. A wheel contains the CLI engine; examples, documentation and skills come with the repository ZIP.

## Examples and design

| Input materials | Brief | What to look for |
|---|---|---|
| [Iris measurements](examples/iris/) | [English](examples/brief.iris.json) | Archived observations; main scatter, no unsupported fitted relationship. |
| [Spring calibration](examples/calibration/) | [English](examples/brief.en.json) | 18 **synthetic** pairs; slope 2.04 mm/N and residual plot. [Preview](docs/gallery/calibration-en.png) |
| Same synthetic measurements | [中文](examples/brief.zh.json) | Same results; independently rendered Chinese layout. [Preview](docs/gallery/calibration-zh.png) |

Use `--layout A`, `B` or `C` for a reading-column, a result-led spread or an editorial composition. See their full previews in each build's `design/` folder. `figures/` holds separate chart sources; `analysis/` and `content/` contain the brief, statistics, processing code and evidence links. Generated research or office files are deliberately absent from Git; the public examples can be rebuilt locally.

## How the code is organised

| Layer | Location | Responsibility |
|---|---|---|
| Researcher / agent guide | [SKILL.md](SKILL.md) | Clarify study design, verify evidence and review the result. |
| Material reader | [materials.py](src/data2poster/materials.py) | Classify inputs; read text, sheet headers or image metadata. No code or macros are run. |
| Analysts | [analysis.py](src/data2poster/analysis.py), [advanced.py](src/data2poster/advanced.py) | Validate numeric rows; descriptive statistics and justified opt-in methods. |
| Figures and design | [charts.py](src/data2poster/charts.py), [chart_modes.py](src/data2poster/chart_modes.py), [poster.py](src/data2poster/poster.py) | Draw charts from data; lay out a physical page and check that text fits. |
| Orchestration | [cli.py](src/data2poster/cli.py) | Check sources and rubric, generate designs, validate and export. |

## Limits worth knowing

No OCR, automatic scientific judgement, citation discovery, arbitrary LaTeX or universal layout engine. One main table and at most two evidence panels per poster. In PPTX the **text and layout** are editable; each figure is an independent image, not an Office chart series. Change numeric data in the original tabular workflow and re-render, rather than hand-editing a plot. Chinese requires an appropriate system font; install Poppler locally if you need the additional Chinese PDF print-normalisation step. Check a full-size crop on the target printer and open the PPTX on the actual presentation computer. Actual Microsoft PowerPoint and physical printing were not validated for this release.

[Academic integrity & privacy](docs/integrity-and-privacy.md) · [Checks and test scope](docs/testing.md) · [Optional academic English editor](optional-skills/academic-english-edit/SKILL.md) · [Influences, not copied code](RESEARCH.md)

**Licensing:** the owner has not selected a licence for the original project. Do not describe this distribution as open source yet. The Iris data retain their own licence; see [project licensing status](LICENSE-STATUS.md) and [third-party notices](THIRD_PARTY_NOTICES.md).
# Data2Poster｜从实验数据到学术海报

[English](README.md) · [详细使用指南](docs/user-guide.zh-CN.md) · [输入字段与方法](references/brief.md) · [发布前清单](docs/publishing.md)

手上只有实验表和记录，没有论文，也能开始。先核对每列数据是什么意思、单位是什么、哪些结论有依据，再排成一页海报。这个顺序不能倒过来。

![中文样张：用明确标记为合成的 18 对弹簧数据演示拟合与残差](docs/gallery/calibration-zh.png)

*这是合成教学示例，不是真实弹簧实验。六档载荷各有三个值，拟合斜率为 2.04 mm/N。另有一份[真实公开数据样张](docs/gallery/iris.png)，使用 150 条鸢尾花测量记录。*

## 在 Windows 上跑通第一个例子

解压 ZIP，进入能看到 `pyproject.toml` 的 **Data2Poster** 目录，在这里打开 PowerShell。使用已安装的 Python 3.12（也支持 3.11，替换第一条的版本号即可）：
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install .
.\.venv\Scripts\python.exe -m data2poster inspect examples/iris work/inventory-01
.\.venv\Scripts\python.exe -m data2poster build examples/iris work/iris-01 --brief examples/brief.iris.json
```

打开 `work/iris-01/final/poster.pdf` 即可看成品。第一次安装可能联网拉依赖，运行不需要付费 API、模型账号、Docker 或 WSL。不会改全局配置。重复运行时，请用新的输出目录名；不能把输出目录放在原材料目录里。

要生成上面的中文海报，运行：
```powershell
.\.venv\Scripts\python.exe -m data2poster build examples/calibration work/spring-zh-01 --brief examples/brief.zh.json
```
需要可用的中文系统字体，详见[字体与印刷说明](docs/walkthrough.md)。Linux 或 macOS 使用 `.venv/bin/python`；命令其余部分相同。仓库带示例、Skill 与说明，安装后的 wheel 包主要用于运行命令行。

## 从自己的材料开始

1. 把数据、说明和评分表放入一个私有文件夹；不要为了做海报改原始记录。先运行 inspect 查看文件、表头和提取后的段落编号。
2. 复制一份[示例 brief](examples/brief.en.json)，填入真实的研究问题、方法、单位，指向笔记的实际行号。没有提供的信息不要编。只有表格时，可以补充研究者明确确认的说明。
3. 运行 build。先查 `analysis/processed_data.csv` 中哪些行被纳入、为何排除，再看 `content/evidence_mapping.json` 核对正文。异常值只标记，不因“不好看”删除。
4. 在 `design/` 并排比较三种版式；想固定布局可传 `--layout A`、`B` 或 `C`。最终目录内有 PDF、PPTX、HTML 和预览 PNG。打印用 PDF，不用缩略图。

## 功能和限制

| 已实现 | 需要人来判断 |
|---|---|
| 读取表格和研究笔记，记录文件哈希和来源行号 | 原始数据是否可信、实验是否可推断因果 |
| 根据所选方法做统计、校验缺失数据、画科研图 | 独立样本与技术重复的区别，检验假设是否成立 |
| A0/A1/A2 和自定义尺寸，三种不同网格 | 学校的品牌规范与评分要求，最终投影和印刷效果 |
| PPTX 的文本和布局元素可单独编辑 | 图表是单独的图片，不是 Office 原生数据系列；改数据后应重算 |

目前每张海报聚焦一张主表、最多两幅证据图；没有 OCR、任意 LaTeX 或自动审稿。已用 Linux 实测流程，未在用户的 Microsoft PowerPoint 和实体打印机上验收。附带的 academic-english-edit 是原创英文科研润色说明，不是未经核实的 Hammer-en。

**主要代码**在 [src/data2poster](src/data2poster/)：材料读取 → 数据分析 → 科研图 → 版式与导出；[SKILL.md](SKILL.md) 是助手入口。只想手动运行 CLI，不用安装任何助手。[测试记录](docs/testing.md)｜[隐私与学术诚信](docs/integrity-and-privacy.md)｜[影响来源](RESEARCH.md)。

原项目尚未正式选定许可证，因此不要标成“已 MIT 开源”。公开鸢尾花数据保留自己的授权。详见[许可状态](LICENSE-STATUS.md)和[第三方说明](THIRD_PARTY_NOTICES.md)。
