# 项目规范（Pre-Rule）

**当前版本 0.1.3**

每次开展项目前加载的 agent 工作准则，用于规范项目文件的组织、存储、更新和可视化。让 agent 在动手前想清楚文件用途与执行顺序，形成文件精简、逻辑清楚、方便人理解和继续使用的项目。

## 主要作用

- **集中实现。** 一项完整用途优先用一个 notebook 完成，读取、处理、检查和绘图按步骤衔接，参数、短函数与解释就近存放。已有工程项目沿用必要的模块和入口。
- **精简存储。** 只保存交付、下游读取或结果复核需要的文件。同结构的参数与指标汇总保存，日常修改复用原文件和路径。
- **规范绘图。** 默认中文、白底、高质量 JPG，相关内容优先合并为大图，子图尽量保持在三列以内。多张图片集中到所属任务的 `fig/`。
- **方便阅读。** README 说明项目目标、入口和结果用法，notebook 解释关键处理的理由与结果含义，让人能从结果追溯代码和输入。

## 如何使用

首次使用，可以向 Codex 发送下面的安装请求。

```text
请从 https://github.com/Haichuan-Zhao/Pre-Rule 安装 .agents/skills/pre-rule，供我的项目使用。
```

安装后，在目标项目中把 `$pre-rule` 与实际任务写在一起，每次开始项目任务时明确调用。例如，下面的请求包含规划和实施。

```text
使用 $pre-rule，整理并分析当前项目的数据，生成结果表和对比图。
先查看已有文件，说明项目树和执行顺序，再完成任务并解释主要结果。
```

只需要结构方案时，可以这样提出。

```text
使用 $pre-rule，为当前项目规划目录树，说明主要文件的作用和执行顺序，先给方案。
```

agent 会先复用合适的入口，按实际内容创建文件和目录，并检查结果是否对应当前输入。你可以在任务中指定路径、交付格式和图表语言，本次明确要求优先。完整准则见 [SKILL.md](.agents/skills/pre-rule/SKILL.md)。

## 数据与实验的组织示例

```text
project/
├── readme.md            # 项目入口、执行顺序和结果位置
├── data/
│   ├── raw/             # 原始数据
│   ├── pro/             # 处理后的数据和参数
│   ├── pro.ipynb        # 读取 raw/，处理后写入 pro/
│   └── fig/             # 数据处理图
└── exp/
    ├── model.ipynb      # 读取已有输入，完成一项实验
    ├── metrics.csv      # 汇总指标
    └── fig/             # 实验结果图
```

`raw/`、`pro/` 和 `pro.ipynb` 同级。多个独立实验在 `exp/` 下按主题建子目录，代码与产物就近存放。单张图可与 notebook 并列，数据量大时按来源或批次分组。目录按实际任务选择，应用和工具开发沿用技术栈的组织方式。

## 手动安装与更新

手动首次安装可执行以下命令。

```bash
git clone https://github.com/Haichuan-Zhao/Pre-Rule.git
cd Pre-Rule
mkdir -p "$HOME/.agents/skills"
cp -R .agents/skills/pre-rule "$HOME/.agents/skills/"
```

已有安装通过原安装方式更新。在本仓库打开 Codex 可使用仓库内的技能。[Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)

版本以技能元数据为准，项目采用 [MIT 许可证](LICENSE)。
