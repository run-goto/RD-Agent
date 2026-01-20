# RD-Agent 架构与流程分析报告

## 1. 整体框架 (Overall Framework)

RD-Agent 是一个旨在自动化数据驱动研发（R&D）流程的 AI 代理框架。其代码库采用了清晰的分层架构，将应用逻辑、工作流编排、核心抽象和具体场景实现分离开来。

### 1.1 核心层级 (Core Layers)

*   **Application Layer (`rdagent/app`)**:
    *   **作用**: 程序的入口点和配置中心。
    *   **关键组件**:
        *   `cli.py`: 统一的命令行入口，负责分发命令（如 `fin_factor`, `data_science`）。
        *   `qlib_rd_loop/factor.py` 等: 具体应用的启动脚本，定义了如何组装 `RDLoop`。
        *   `conf.py`: 定义了不同任务的配置（`PropSetting`），指定了该任务所需的具体类路径（如使用哪个 Scenario 或 Coder）。

*   **Workflow Layer (`rdagent/components/workflow`)**:
    *   **作用**: 编排 R&D 的宏观流程。
    *   **关键组件**:
        *   `RDLoop` (`rdagent/components/workflow/rd_loop.py`): 核心控制器。它定义了标准的研发迭代周期：**提出假设 -> 生成实验 -> 编写代码 -> 运行实验 -> 反馈总结**。

*   **Components Layer (`rdagent/components`)**:
    *   **作用**: 提供可复用的功能模块。
    *   **关键组件**:
        *   `Coder` (`rdagent/components/coder`): 负责代码生成。核心实现是 `CoSTEER`，它是一个基于进化算法和 RAG 的开发者代理。
        *   `Runner`: 负责在特定环境中执行代码。

*   **Core Layer (`rdagent/core`)**:
    *   **作用**: 定义系统的基础抽象和接口。
    *   **关键组件**:
        *   `Scenario` (`scenario.py`): 定义任务背景和数据。
        *   `EvolvingAgent` (`evolving_agent.py`): 定义了基于反馈的通用进化代理逻辑 (`EvoAgent`, `RAGEvoAgent`)。
        *   `Proposal`, `Experiment`, `Evaluation`: 定义了 R&D 流程中的数据对象。

*   **Scenarios Layer (`rdagent/scenarios`)**:
    *   **作用**: 针对具体业务领域的具体实现。
    *   **关键组件**:
        *   包含 `qlib` (量化), `data_science` (Kaggle) 等子目录。
        *   每个场景下具体实现了 `HypothesisGen`, `Coder`, `Runner` 等接口。

---

## 2. 重要流程 (Important Processes)

RD-Agent 的核心在于其自动化的 R&D 闭环。以下梳理了从初始化到完整迭代的关键流程。

### 2.1 初始化流程 (Initialization)

1.  **启动**: 用户通过 CLI 运行命令，例如 `rdagent fin_factor`。
2.  **配置加载**: 系统加载对应的 `PropSetting` (例如 `FactorBasePropSetting`)。此配置包含了所有需要动态加载的类的路径。
3.  **循环实例化**: 初始化 `FactorRDLoop` (继承自 `RDLoop`)。
    *   在此过程中，`RDLoop` 会根据配置实例化 `Scenario`, `HypothesisGen`, `Coder` (通常是 `CoSTEER`), `Runner`, `Summarizer`。
    *   初始化 `Trace` 对象，用于记录整个会话的历史。

### 2.2 R&D 迭代循环 (The RD-Loop)

`RDLoop` 维护主循环，主要包含以下步骤（对应 `Research` 和 `Development` 两个阶段）：

#### 阶段 1: Research (提出想法)
1.  **Hypothesis Generation**:
    *   调用 `self.hypothesis_gen.gen(self.trace)`。
    *   代理根据 `Trace` 中的历史成功/失败经验，提出新的假设 (`Hypothesis`)。
2.  **Experiment Generation**:
    *   调用 `self.hypothesis2experiment.convert()`。
    *   将自然语言描述的假设转换为结构化的实验描述 (`Experiment`)。

#### 阶段 2: Development (实现与验证)
3.  **Coding (代码实现)**:
    *   调用 `self.coder.develop(exp)`。
    *   **内部流程 (CoSTEER)**:
        *   `CoSTEER` 内部维护一个 `RAGEvoAgent`。
        *   **Retrieve**: 从知识库中检索相关的代码片段或模式。
        *   **Evolve**: 生成或修改代码以满足实验需求。
        *   **Evaluate**: 对生成的代码进行静态检查或单元测试。
        *   **Loop**: 如果代码有问题，进行多轮自我修正 (Self-Correction)。
    *   输出: 包含可执行代码的 `Workspace`。

4.  **Running (实验运行)**:
    *   调用 `self.runner.develop(exp)`。
    *   在真实环境（如 Qlib 回测环境）中执行代码。
    *   捕获运行日志、性能指标、或者运行时异常。

5.  **Feedback (反馈与学习)**:
    *   调用 `self.summarizer.generate_feedback()`。
    *   分析运行结果，生成结构化的 `Feedback`。
    *   **Trace Update**: 将本次迭代的 (Experiment, Feedback) 存入 `Trace`。这些信息将指导下一轮的 Hypothesis Generation，形成闭环。

### 2.3 进化与知识管理 (Evolution & Knowledge)

*   **任务内进化 (Inner Loop)**: 在 `CoSTEER` 内部，代理通过 `RAGEvoAgent` 进行多步推理和修改，确保生成的代码在语法和逻辑上是正确的。
*   **跨任务进化 (Outer Loop)**: 通过 `Trace` 和 `KnowledgeBase`，代理从之前的实验结果中学习。成功的代码和策略会被沉淀，失败的尝试会被记录以避免重蹈覆辙。
