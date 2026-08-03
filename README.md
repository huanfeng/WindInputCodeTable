# 清风输入法 第三方词库

清风输入法的第三方输入方案仓库。方案以 zip 包形式发布，在输入法设置页导入使用。

> **版本适配说明**：当前 `main` 分支的方案格式（`.schema.toml`）仅适配 Rust 重写后的**最新版**清风输入法。
> 若使用旧版（Go 版）输入法，请切换到 [`v0`](../../tree/v0) 分支获取旧格式（`.schema.yaml`）方案。

## 可用方案

| 方案 | 类型 | 说明 |
|------|------|------|
| 晶晶码 (jjm) | 形码 | 晶晶码输入方案，支持纯码表和拼音混合两种模式 |
| 创码 (chuangma) | 形码 | 创码输入方案，支持纯码表和拼音混合两种模式 |
| 飞鹰声形码 (fysxm) | 形码 | 飞鹰声形码输入方案，支持纯码表和拼音混合两种模式 |
| 虎字 (tiger) | 形码 | 虎字输入方案，支持纯码表和拼音混合两种模式 |
| 虎词 (tigress) | 形码 | 虎词输入方案，支持纯码表和拼音混合两种模式 |
| 五笔06 (wubi06) | 五笔 | 新世纪五笔06输入方案，支持纯码表和拼音混合两种模式 |
| 五笔98 (wubi98) | 五笔 | 五笔98输入方案，支持纯码表和拼音混合两种模式 |
| 朕码 (zm) | 形码 | 朕码输入方案，支持纯码表和拼音混合两种模式 |

每个方案都发布为两个变体：**纯码表**与**码表+拼音混输**。

## 安装

1. 到本仓库 [Releases](../../releases/latest) 下载所需方案的 `{方案ID}-{版本}.zip`；
2. 打开输入法设置 → **方案管理** → **导入方案包**，选中该 zip；
3. 确认导入预览后完成导入，在方案列表中启用。

zip 的内部布局即主程序的**方案包 v2 格式**——条目名就是 `schemas/` 根的相对路径（零目录前缀），
导入端无需改写任何路径，直接落到用户配置目录：

```
%APPDATA%\WindInput\schemas\
├── tiger.schema.toml
├── tiger_pinyin.schema.toml
└── tiger\
    ├── tiger.dict.yaml
    ├── tiger.extended.dict.yaml
    └── tiger.custom.dict.yaml
```

> 手工解压到该目录同样可用，但需重启输入法服务或在设置页触发方案重建缓存后才生效。

### 在线下载（协议已定，客户端尚未实现）

构建脚本会随 Release 一并发布 `index.json` 方案清单，供将来的在线安装入口使用。
**当前版本的输入法没有在线下载功能**，请按上一节走本地 zip 导入。

清单获取方式：

```
# 最新 release 信息
GET https://api.github.com/repos/huanfeng/WindInputCodeTable/releases/latest

# 从 release assets 中取 index.json 的 browser_download_url 后下载
GET {index.json 的 browser_download_url}

# 按清单中的 download.file 找到对应 zip 资产下载，校验 download.sha256
```

`index.json` 结构：

```jsonc
{
  "version": 1,
  "released_at": "2026-08-03T00:00:00Z",
  "schemas": [
    {
      "id": "tiger", "name": "虎字", "version": "1.0.0",
      "author": "群友", "source": "群友", "description": "…",
      "category": "xingma", "icon_label": "字", "min_app_version": "1.0.0",
      "variants": [
        { "id": "tiger",        "name": "虎字（纯码表）",  "default": true },
        { "id": "tiger_pinyin", "name": "虎字+拼音混合" }
      ],
      "download": { "file": "tiger-1.0.0.zip", "size": 612249, "sha256": "…" }
    }
  ]
}
```

## 目录结构

```
schemas/
└── {方案ID}/
    ├── schema.yaml              仓库元信息（仅本仓构建脚本读，不打包、主程序不读）
    ├── {变体ID}.schema.toml     方案配置（主程序真正读的文件）
    └── {方案ID}/
        └── *.dict.yaml          词典（Rime 格式）
```

打包时排除 `schema.yaml`，其余原样进 zip——即 zip 内部结构与本目录一致。
`.schema.toml` 里的所有相对路径都以 `schemas/` 根为基准（如 `tiger/tiger.dict.yaml`）。

---

# 贡献指南

欢迎提交新的输入方案。在 `schemas/` 下建一个以方案 ID 命名的目录（英文小写 + 数字，如 `wubi86`），
放入下述三类文件，然后提 PR。

## 1. `schema.yaml` —— 仓库元信息

**只供本仓构建脚本使用**：生成 `index.json`、决定打包哪些变体。主程序不读它。

```yaml
id: your_schema_id
name: "方案名称"
version: "1.0.0"
author: "你的名字"
source: "来源说明"
description: "方案描述"
category: "xingma"           # xingma | wubi | shuangpin | pinyin | other
icon_label: "图"
min_app_version: "1.0.0"

variants:
  - id: your_schema_id
    name: "变体名称"
    schema_file: "your_schema_id.schema.toml"
    default: true
  - id: your_schema_id_pinyin
    name: "变体名称+拼音混合"
    schema_file: "your_schema_id_pinyin.schema.toml"
```

构建脚本会强制以下规则，不满足直接构建失败：

| 规则 | 级别 | 说明 |
|---|---|---|
| 字段齐全 | 错误 | 上表所有字段皆必填，`variants` 不能为空 |
| `category` 白名单 | 错误 | 只接受 `xingma` / `wubi` / `shuangpin` / `pinyin` / `other` |
| `icon_label` 单字符 | 错误 | 必须**恰好一个**字符（状态栏图标用） |
| `variants` 恰一个默认 | 错误 | 有且仅有一个变体标 `default: true` |
| `variant.id` 唯一 | 错误 | 同一方案内不得重复 |
| `variant.id` 对得上 | 错误 | 必须与对应 `.schema.toml` 中 `[schema].id` 完全一致 |
| 引用的词典存在 | 错误 | `[[dictionaries]].path` 指向的文件必须真实存在 |
| `import_tables` 已覆盖 | 错误 | 码表词库的 `import_tables` 子表必须都有 `[[dictionaries]]` 声明（见下文） |
| 有 `[encoder]` | 警告 | 码表方案缺造词规则时提示，不阻断构建 |
| `base_sort` 匹配数据 | 警告 | 声明 `weight` 但主词库无权重列时提示改用 `natural` |

命名约定（构建脚本不强制，但请保持一致）：

- `schema.yaml` 的 `name` 与主变体 `.schema.toml` 的 `[schema].name` 用同一个名字；
- 两处的 `version` 都用三段式（`1.0.0`）；
- 混输变体的 `icon_label` 统一用「中」，与主程序内置混输方案一致。

## 2. `{变体ID}.schema.toml` —— 方案配置

这是主程序真正加载的文件，字段与内置方案 `data/schemas/*.schema.toml` 同构。

**只写引擎固定参数。** 行为类开关（顶码上屏、满码自动上屏、调频、造词开关、临时拼音等）
一律由主程序的全局配置 `[schema.codetable]` / `[schema.mix]` / `[input.temp_pinyin]` 提供，
并由用户在设置页调整；写进方案文件只会与用户设置打架。

### 码表方案

```toml
[schema]
id = "tiger"                  # 必须等于 schema.yaml 中对应 variant 的 id
name = "虎字"
icon_label = "字"             # 状态栏图标，单字符
version = "1.0.0"
author = "群友"
description = "虎字输入方案"

[engine]
type = "codetable"            # codetable | pinyin | mixed

[engine.codetable]
max_code_length = 4           # 最大码长；缺省回退 4
base_sort = "weight"          # weight（默认，按权重降序）| natural（按文件出现序）
                              # 按词库实际有没有权重列来选，见下方「排序相关字段」

# —— 每个词典文件都要在此单独声明一条，见下方「词典声明」——
[[dictionaries]]
id = "tiger_main"
label = "虎字主词库"          # 设置页词库管理中的显示名
description = "含单字与词组"
path = "tiger/tiger.dict.yaml"
type = "rime_codetable"       # rime_codetable | rime_pinyin | codetable
default = true                # 主词库，恒加载
base_order = 0

[[dictionaries]]
id = "tiger_extended"
label = "扩展词库"
path = "tiger/tiger.extended.dict.yaml"
type = "rime_codetable"
default_enabled = true        # 附加库：true=默认启用，false=默认关闭（用户可在设置页开关）
base_order = 1

# 造词取码规则。缺此段则该方案无法造词/加词。
[encoder]
max_word_length = 10

[[encoder.rules]]
length_equal = 2              # 二字词
formula = "AaAbBaBb"          # 大写=第几个字，小写=该字编码的第几码

[[encoder.rules]]
length_equal = 3
formula = "AaBaCaCb"

[[encoder.rules]]
length_in_range = [4, 10]     # 四至十字词
formula = "AaBaCaZa"          # Z = 最后一个字
```

可选的拆字提示（悬停显示「如何输入」，路径相对 `schemas/` 根）：

```toml
[engine.chaizi]
db_path = "tiger/tiger_chaizi.txt"    # `字<Tab>字根<Tab>编码` 文本
font_path = "tiger/ZiGen.ttf"         # 字根字体
font_family = "黑体字根"               # 取自 TTF name 表的家族名
```

> 字根字体只有落在 **BMP 私用区（U+E000–U+F8FF）** 的码位才会被渲染，
> 放在补充私用区（Plane 15/16）的字根会「装了不显示」。

### 混输方案（码表 + 拼音）

混输方案本身不带词典，只声明由哪两个方案组成：

```toml
[schema]
id = "tiger_pinyin"
name = "虎字拼音"
icon_label = "中"
version = "1.0.0"
author = "群友"
description = "虎字+拼音混合输入方案，虎字优先，拼音补充"

[engine]
type = "mixed"

[engine.mixed]
primary_schema = "tiger"      # 同一包内的码表方案 id
secondary_schema = "pinyin"   # 主程序内置拼音方案，照写即可
codetable_weight_boost = 10000000   # 码表精确匹配提权基线；缺省回退 10000000
```

用户数据按引用关系继承：用户词/临时词跟随主方案，拼音词频跟随拼音方案。
融合策略（是否显示来源标记、混入英文、最短拼音长度等）走全局 `[schema.mix]`，方案文件不要写。

### 词典声明：`import_tables` 在码表方案里**不生效**

这是本仓踩过的坑，务必注意：

> **主程序只对 `rime_pinyin` 类型的词库展开 `.dict.yaml` 头部的 `import_tables`。**
> `rime_codetable` 走另一条加载路径，完全不解析这个键。

也就是说，码表方案里靠 `import_tables` 引入的子表**一条词都不会被加载**，且没有任何报错——
词库看起来在包里，实际从未进过引擎。虎词方案曾因此丢掉 13 万条核心词组。

正确做法是**每个 `.dict.yaml` 都在 `.schema.toml` 里单独写一条 `[[dictionaries]]`**：

```toml
# tigress.dict.yaml 头部若写着 import_tables: [tigress_ci, tigress_simp_ci]
# 就必须为这两个子表各补一条声明：
[[dictionaries]]
id = "tigress_ci"
path = "tigress/tigress_ci.dict.yaml"
type = "rime_codetable"
default_enabled = true
base_order = 1

[[dictionaries]]
id = "tigress_simp_ci"
path = "tigress/tigress_simp_ci.dict.yaml"
type = "rime_codetable"
default_enabled = true
base_order = 2
```

构建脚本会检查这一点：码表词库声明了 `import_tables` 但子表没进 `[[dictionaries]]` 时直接报错。
`.dict.yaml` 里的 `import_tables` 可以保留（对 Rime 等其它输入法仍有意义），不冲突。

### 词库排序相关字段

| 字段 | 作用 |
|---|---|
| `base_order` | **库间**硬分档（小整数，越小越前）。仅在候选等权时生效，与词条数无关。主库配 0，扩展库依次 1/2/3 |
| `default_weight` | 设置后**覆盖整库所有条目的权重**。用于无 weight 列的附加库——不设则整库权重为 0，在 `base_sort="weight"` 下沉底 |
| `default` | 主词库标记，恒加载、不可关闭。每方案恰一个 |
| `default_enabled` | 附加库的默认开关状态；用户可在设置页覆盖 |
| `weight_spec` | 权重分布的事实记录。**当前主程序未接线**，写了不影响行为，仅供设计者查阅 |

**`base_sort` 按数据实情选，不要照抄。** 判据是词库正文**到底有没有第 3 列数字权重**——
注意这与头部 `columns:` 的声明无关：本仓多个方案头部声明了 `weight` 列，正文却只有
`文字<Tab>编码` 两列。

- 正文有真实权重 → `weight`。同码内按权重降序，权重相同时自动回退文件出现序；
- 正文无权重列 → `natural`。此时写 `weight` 也能得到**相同结果**（全库等权 ⇒ 回退出现序），
  但那是巧合而非声明：一旦将来给词库补上权重列，排序语义会静默改变，且没有任何提示。

构建脚本会检查这一点并在不匹配时警告。当前各方案的取值与依据：

| 方案 | `base_sort` | 依据 |
|---|---|---|
| tiger / tigress | `weight` | 主表 11.3 万条中 14% 带权重（1 ~ 1035 万），其余靠出现序 |
| wubi06 | `weight` | 全库带权重，但只有 23 个取值——是粗粒度常用度分档 |
| chuangma / fysxm / jjm / wubi98 / zm | `natural` | 正文仅两列，无权重列 |

`weight_spec` 请填**实测值**。它虽未接线，但错误的值会误导后来的调参者：本仓此前三个方案
都写着 `median=10 / max=890 / min=5`，与真实分布差了四个数量级。

> 同样**未接线**、写了不生效的还有：`[engine.codetable].input_chars`、`[encoder].exclude_patterns`。
> 这几个字段在主程序里只有结构定义、没有消费点，不要依赖它们表达约束。

## 3. `*.dict.yaml` —— 词典

Rime 词典格式：YAML 头部 + `...` 分隔行 + 正文，正文每行 `文字<Tab>编码<Tab>权重`。

主程序的解析器**不是 librime**，对头部各键的支持情况如下，与 Rime 有实质差异：

| 头部键 | 主程序行为 |
|---|---|
| `columns:` | ✅ 支持，块序列与流式 `[text, code, weight]` 都认。**缺 `code` 列 → 整库跳过；缺 `text` 列 → 整库丢弃**；整段未声明则按 `[text, code, weight]` 探测列序并告警 |
| `import_tables:` | ⚠️ **仅 `rime_pinyin` 生效**，码表方案必须改用 `[[dictionaries]]`（见上节） |
| `sort:` | ❌ **不解析**，只在日志里告警。`by_weight` / `original` 都不起作用——排序请用 `base_order`、`default_weight`、`base_sort` |
| `encoder:` | ❌ 不读。造词规则必须写在 `.schema.toml` 的 `[encoder]` 段 |
| `use_preset_vocabulary:` | ❌ 不支持。因此 `50%` 这类**相对权重会降级为 0** |
| `name:` / `version:` | 记录性质，不影响加载 |

正文的约定：

- 分隔符是 **Tab**，不是空格；
- `#` 开头为注释行。Rime 生态里 `##` 开头的「分组名」不是 Rime 语义，本程序按普通注释跳过；
- 权重列缺失或非数字 ⇒ 该条权重为 0；
- `columns:` 中声明但主程序不使用的列（如 `stem`）**仍须写在声明里**——列名占位会顺延其后各列的下标，漏写会导致权重列错位。

## 4. 构建与发布

推到 `main` 分支且改动落在 `schemas/**` 时，GitHub Actions 会自动构建并发布 Release。

本地手工构建：

```bash
cd scripts
go run build.go
```

产物输出到 `dist/`：每个方案一个 zip，外加一份 `index.json`。
构建过程会执行上文所有校验规则；缺少 `[encoder]` 只警告不阻断（确有方案不需要造词功能）。
