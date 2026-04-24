# SuperDL-frame

> Claude Code 插件 -- 交互式 ML 训练项目脚手架生成器

**SuperDL-frame** (Super Deep Learning - Frame) 是一个 [Claude Code](https://claude.ai/code) 插件，通过 8 阶段交互式工作流，从用户的模型架构和数据预处理规格出发，自动生成完整的、可运行的 Python ML 训练项目包。

## 功能特性

- **8 阶段引导式工作流** -- 从模型分析到代码生成，逐步收集需求
- **蓝图模板系统** -- `.bp` 模板文件 + 插槽标记，自动填充用户配置
- **模块化架构** -- 9 个核心模块 + 12 个可选模块，按需组合
- **完整项目生成** -- 模型接口、数据处理、训练循环、预测管线、CLI 工具一站生成
- **Agent 工作流（可选）** -- 生成 Claude Agent 定义，支持 Plan->Train->Review->Archive 自动训练循环

## 安装

### 方式一：Marketplace 安装（推荐）

```bash
# 添加 marketplace
claude plugin marketplace add SuShuheng/SuperDL-frame

# 安装插件
claude plugin install superdl-frame
```

### 方式二：手动安装

```bash
# 克隆仓库到 Claude Code 插件目录
git clone https://github.com/SuShuheng/SuperDL-frame.git ~/.claude/plugins/superdl-frame
```

安装后在 Claude Code 中通过 `/superdl-frame:scaffold-project` 触发。

## 使用方法

在 Claude Code 会话中输入：

```
/superdl-frame:scaffold-project
```

插件将引导你完成以下 8 个阶段：

### 阶段 1: 模型分析

提供你的模型架构（代码片段或自然语言描述），插件会解析：
- 类名、`__init__` 参数、`forward()` 输入/输出形状
- 模型配置字段、YAML 模板

### 阶段 2: 预处理设计

定义数据如何从原始格式变为模型输入张量：
- 数据格式（PNG/JPG 图像、NIfTI 体数据、CSV 表格等）
- 预处理步骤（归一化、缩放、Patch 提取等）
- 文件命名模式和标签格式

### 阶段 3: 项目结构

设置项目元数据：
- 包名、CLI 入口点名称
- 项目描述、作者、许可证
- 配置文件数量

### 阶段 4: 模块选择

选择可选功能模块：

| 可选模块 | 功能 |
|----------|------|
| `training_tricks` | MixUp、HEM、梯度累积、层冻结 |
| `memory_preload` | 数据集全部缓存到内存 |
| `augmentation` | 训练时数据增强管线 |
| `tta` | 测试时增强 (Test-Time Augmentation) |
| `postprocessing` | 阈值优化、患者级聚合 |
| `agent_workflow` | Claude Agent 自动训练循环定义 |

### 阶段 5: CLI 设计

定义命令行接口结构，标准命令包括：
- `train`: --config, --verbose, --resume, --experiment-name
- `pred`: --config/--model, --data, --output, --verbose
- `get`: --path (导出配置模板)
- `version`: 显示版本

### 阶段 6: 设计审查

自动验证完整设计：
- 接口一致性检查
- 插槽数据完整性
- 模块依赖图验证
- 冲突检测

### 阶段 7: 实现计划

为每个文件生成详细的实现计划，包括模板映射和插槽填充方案。

### 阶段 8: 代码生成

生成全部项目文件并验证：
- `pip install -e .` 安装测试
- CLI 冒烟测试
- `pytest` 单元测试

## 蓝图系统

蓝图文件 (`.bp`) 是包含插槽标记的源代码模板。处理流程：

1. **读取** `.bp` 模板文件
2. **收集** 阶段 1-5 产生的插槽数据
3. **填充** `<<SLOT:name>>` 标记
4. **处理条件块** -- `<<CONDITIONAL_SLOT:name:module>>` 根据模块选择保留或移除
5. **处理可选项** -- `<<OPTIONAL_SLOT:name>>` 使用默认值或用户覆盖值
6. **写入** 最终文件到输出目录

### 插槽类型

| 类型 | 语法 | 行为 |
|------|------|------|
| 必填插槽 | `<<SLOT:name>>` | 必须由用户输入填充 |
| 可选插槽 | `<<OPTIONAL_SLOT:name>>default<</OPTIONAL_SLOT>>` | 有默认值，用户可覆盖 |
| 条件插槽 | `<<CONDITIONAL_SLOT:name:module>>` | 仅在模块被选中时保留 |
| 重复插槽 | `<<REPEAT_SLOT:name:source>>` | 按源列表逐项展开 |

## 生成项目结构

```
<project_root>/
  src/
    model/
      model_interface.py       # 模型接口协议
      model_factory.py         # 模型工厂
    data/
      preprocessing.py         # 数据预处理
      dataset.py               # 数据集类
      splitting.py             # 数据划分
      memory_preloader.py      # 内存预加载 (可选)
      augmentation.py          # 数据增强 (可选)
    training/
      loss.py                  # 损失函数
      early_stopping.py        # 早停机制
      trainer.py               # 训练循环
    prediction/
      predictor.py             # 预测管线
      postprocessing.py        # 后处理 (可选)
    cli/
      main.py                  # CLI 入口
      train_cmd.py / train_impl.py
      predict_cmd.py / predict_impl.py
      get_cmd.py / utils.py
    utils/
      config.py, seeding.py, logger.py, metrics.py ...
  configs/                     # YAML 配置模板
  tests/                       # pytest 测试
  pyproject.toml               # 项目打包配置
```

## 模块注册表

### 核心模块（始终包含）

`model_interface` -> `preprocessing` -> `config` -> `seeding` -> `dataset` -> `rich_output` -> `trainer_base` -> `predictor_base` -> `cli_base`

### 可选模块（按需选择）

`memory_preload` / `checkpoint_resume` / `training_tricks` / `loss_toolbox` / `optimizer_toolbox` / `augmentation` / `tta` / `batch_inference` / `postprocessing` / `agent_workflow` / `testing` / `packaging`

详细依赖关系和冲突检测规则见 [module-registry.md](plugins/superdl-frame/docs/module-registry.md)。

## 仓库文件结构

```
SuperDL-frame/                    # Marketplace 仓库
  .claude-plugin/
    marketplace.json              # Marketplace 注册表
  plugins/
    superdl-frame/                # 插件目录
      .claude-plugin/
        plugin.json               # 插件元数据
      blueprints/                 # 蓝图模板文件
        model/                    # 模型相关蓝图
        config/                   # 配置相关蓝图
        data/                     # 数据相关蓝图
        training/                 # 训练相关蓝图
        prediction/               # 预测相关蓝图
        utils/                    # 工具蓝图
        cli/                      # CLI 蓝图
        packaging/                # 打包蓝图
        testing/                  # 测试蓝图
        docs/                     # 文档蓝图
        claude/                   # Agent 定义和技能蓝图
      docs/
        blueprint-spec.md         # 蓝图插槽规范
        module-registry.md        # 模块注册表
      skills/
        scaffold-project/
          SKILL.md                # 主技能入口
```

## 技术栈

- **目标项目**: Python 3.9+, PyTorch 2.0+, Typer CLI, YAML 配置
- **蓝图引擎**: Claude Code 插槽标记系统
- **CLI 框架**: Typer
- **测试**: pytest
- **打包**: setuptools + pyproject.toml

## 许可证

[Apache License 2.0](LICENSE)

## 作者

SuShuHeng
