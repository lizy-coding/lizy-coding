<div align="center">

# 👋 Hi, I'm Lizy

### 🧠 IoT · Flutter · AI Agent Engineering

围绕 IoT 设备能力与跨平台业务场景，  
使用 AI Agent 连接需求拆解、工程实现、质量验证与持续交付。

Building IoT and Flutter applications through  
AI-assisted engineering and agent-orchestrated workflows.

</div>

---

# 🚀 关于我

我是一名长期从事 **IoT 与 Flutter 跨平台开发** 的工程师。

过往工作主要围绕设备连接、系统能力接入、平台插件和复杂状态治理展开：

**Flutter 与跨平台工程**

- Android、macOS、Windows 平台能力接入与业务适配。
- Flutter Plugin、MethodChannel / EventChannel 与原生接口封装。
- 原生能力向 Dart API 的稳定映射，以及平台差异与降级策略。
- 桌面窗口、文件选择、媒体播放与复杂界面交互。
- 异步状态、订阅和应用生命周期管理。

这些经历让我持续关注一个问题：

> 如何把依赖设备、平台和异步状态的复杂需求，  
> 转化为边界清晰、可以验证、能够持续交付的业务能力。

如今 LLM 提供了很多有效的工作流

**AI Agent 与工程实践**

- 使用 Agent 辅助需求拆解、插件开发、功能实现与问题定位。
- 用项目上下文、架构规则和任务契约约束代码修改。
- 探索基于 LangGraph 的任务编排、隔离执行与评审集成。
- 结合静态分析、自动化测试和真实平台运行验证开发结果。

---

# 📡 IoT & Cross-platform Experience

IoT 开发不只是连接设备，也包括设备状态、权限、生命周期、异常恢复和平台差异的系统治理。

### 🔌 设备与系统能力

* Bluetooth / BLE 设备发现与通信
* USB 设备枚举、权限申请和热插拔监听
* 电池状态、系统事件与后台任务
* Android 与桌面系统能力封装
* 设备事件流和 Flutter 状态同步

### 🖥 跨平台业务适配

* Android、macOS、Windows 差异治理
* Flutter Plugin 与 MethodChannel 设计
* 原生能力向 Dart API 的稳定映射
* 桌面文件选择、窗口和媒体能力
* 平台可用性、降级策略与异常边界

### 📦 相关项目

🛠 Flutter Forge

**把 Flutter 的底层机制、工程架构与跨平台能力，变成可以运行、交互和观察的学习现场。**

23 个学习模块覆盖三棵树、事件循环、状态管理、动效与平台能力。v1.2.10 新增 **GenUI 模块**（AI 生成界面的渐进渲染管线）与**网络诊断模块**（桌面网络探测与结构化报告），并提供 macOS / Windows / Android / Web 四端安装包。

[项目仓库](https://github.com/lizy-coding/flutter_forge) · [在线体验](https://lizy-coding.github.io/flutter_forge/) · [下载安装包](https://github.com/lizy-coding/flutter_forge/releases)

![Flutter Forge：学习工作台与网络诊断模块](assets/forge_home_netdiag.png)

📐 BoundaryLens

**让架构边界从口头约定，变成静态分析可以执行的规则。**

规则契约约束模块依赖方向、保护模块公共入口，越界在 IDE 与 CI 中直接标红；提供 CLI 与 IntelliJ IDEA 双端集成。

[项目仓库](https://github.com/lizy-coding/BoundaryLens) · [下载安装](https://github.com/lizy-coding/BoundaryLens/releases)

<p align="center">
  <img width="49%" alt="IDEA 中越界依赖标红" src="assets/boundarylens_boundary_error.png">
  <img width="49%" alt="IDEA 中的规则提示" src="assets/boundarylens_timer_warning.png">
</p>


🎨 G-code Core

**面向 Flutter 应用的 G-code 解析、轨迹构建、播放控制与图形可视化组件。**

从加工指令到运动轨迹再到场景绘制，将文本指令变成可以观察的加工过程；当前结合 Flutter GPU 实现渲染，发布包支持 macOS 与 Android。

[项目仓库](https://github.com/lizy-coding/gcode_core)

![G-code Core 绘制演示](assets/gcode_print.gif)


🧠 Agent Hub

**基于 LangGraph 的工作区管理与开发任务编排实践。**

通过项目注册表组织工程上下文，将能力分析、任务拆解、Worker 执行、范围检查与结果验证连接起来；任务在受管 worktree 中执行，Flutter Forge 是主要落地工程。

[项目仓库](https://github.com/lizy-coding/agent-hub)


---

# 🤖 AI-assisted Plugin Engineering

在当前阶段，我仍然持续借助 AI Agent 建设 Flutter 插件和跨平台基础能力。

Agent 可以显著提高实现速度，但平台插件涉及原生 API、生命周期、线程、权限和系统差异，不能只依赖代码生成结果。因此，我更关注如何让 Agent 在明确的工程约束中工作。


# 🚀 近期进展

- **FlutterForge v1.2.10**：GenUI 模块落地——A2UI 消息渐进渲染、动作分级本地过滤（零模型调用）；新增桌面网络诊断模块；macOS / Windows / Android / Web 四端 CI 出包。
- **BoundaryLens 0.7.1**：首次分发——规则契约、模块公共入口保护，CLI 与 IDEA 双端集成。
- **Agent Hub**：LangGraph 编排持续实战——worktree 隔离执行、范围检查与结果验证。

> 从 IoT 与跨平台经验出发，  
> 借助 Agent 建设工程能力，  
> 再通过编排系统持续完成真实业务交付。

---

# 🧠 Engineering Philosophy

> AI Native ≠ Generate Everything
>
> AI Native =
>
> * Explicit Context
> * Clear Boundaries
> * Structured Execution
> * Verifiable Results
> * Human Accountability

我相信：

* IoT 业务首先需要尊重真实设备和平台边界
* Agent 可以提升执行效率，但不能跳过工程验证
* Prompt 只能表达意图，契约才能约束执行
* Worker 完成任务不代表业务已经验收
* 自动化测试不能完全替代真实平台验证
* 基础设施的价值最终必须通过业务交付体现
* 可持续的 AI 开发依赖编排、治理和反馈闭环

---

# ✍️ Technical Writing

我会持续记录 Flutter、IoT、跨平台 Plugin、Agent 编排、LangGraph、性能与稳定性治理相关实践。

📚 [掘金](https://juejin.cn/user/2085122730895063/posts)


---

# 📫 Contact

📧 [zhenyu_li1998@163.com](mailto:zhenyu_li1998@163.com)

---

<div align="center">

### From connected devices to orchestrated delivery.

IoT experience defines the boundaries.  
Engineering systems provide the foundation.  
Agent orchestration turns them into continuous delivery.

</div>
