<div align="center">

# 👋 Hi, I'm Lizy

**IoT · Flutter · AI Agent Engineering**

`Dart`　`Kotlin`　`Python`　`C`

[掘金](https://juejin.cn/user/2085122730895063/posts) · [技术笔记](https://github.com/lizy-coding/blog_documents) · [Email](mailto:zhenyu_li1998@163.com)

</div>

## 关于我

我从智能制造设备软件做起，后来转向跨平台应用开发。平时喜欢把联调中的问题做成实验，把重复的检查写成工具。

- **设备开发**　用 C 做设备通信和数据采集，调试串口与 TCP/IP 连接，参与现场排障和性能优化。
- **跨平台应用**　用 Kotlin 接入 Android 原生能力，用 Dart 和 Flutter 封装 BLE、USB 和设备事件订阅，参与移动端基础工程搭建。
- **工业软件**　参与从零搭建 Windows 和 macOS 客户端，负责设备控制、算法接入和加工状态同步，也协调三人小组的需求梳理、迭代分工与回归测试。
- **Agent 开发**　最初用 AI 辅助编码，后来开始用 Python 和 LangGraph 开发多仓库任务编排工具。

## 🛠 主要项目

### [Flutter Forge](https://github.com/lizy-coding/flutter_forge) · 交互式 Flutter 实验室

设备断线重连后，旧连接的最后一条消息有时会比新状态更晚到。我把这个场景做成了 Stream 实验，可以逐条回放，比较直接更新界面和先校验连接代次的区别。

[Flutter Forge v1.2.18](https://github.com/lizy-coding/flutter_forge/releases/tag/v1.2.18) 收录 36 个模块，其中 25 个支持 Web。左图是搜索请求乱序，右图是用 GenUI 固定消息回放的布局约束实验。

<p align="center">
  <a href="https://lizy-coding.github.io/flutter_forge/#/stream-event-replay"><img width="49%" src="assets/forge-stream.png" alt="Stream 回放，比较按到达顺序更新与按请求修订号更新的结果"></a>
  <a href="https://lizy-coding.github.io/flutter_forge/#/genui-workbench"><img width="49%" src="assets/forge-genui.png" alt="GenUI 布局实验，紧约束下子组件期望宽度 120 dp，实际宽度 240 dp"></a>
</p>

<p align="center">
  <a href="https://lizy-coding.github.io/flutter_forge/#/stream-event-replay">Stream 事件回放</a> · <a href="https://lizy-coding.github.io/flutter_forge/#/genui-workbench">GenUI 约束实验</a> · <a href="https://lizy-coding.github.io/flutter_forge/">在线体验</a>
</p>

### [Agent Hub](https://github.com/lizy-coding/agent-hub) · 多仓库任务编排

我给每个仓库登记模块边界和验证命令。Agent Hub 根据任务依赖安排执行顺序，让 Worker 在独立的 Git worktree 里修改代码，再检查改动范围和测试结果。

发布 [Flutter Forge v1.2.18](https://github.com/lizy-coding/flutter_forge/releases/tag/v1.2.18) 时，Android 包首次上传超时。我用 Agent Hub 从原有清单恢复发布，随后重新下载四个附件，逐一核对 SHA-256。

```text
v1.2.18   SHA-256 (prefix)
Android   42799a230979  OK
macOS     19f3dd83388a  OK
Web       edd46f6ace2c  OK
Windows   e462b0c0e5e3  OK
```

[任务拆分源码](https://github.com/lizy-coding/agent-hub/blob/main/src/agent_hub/graphs/decomposition.py) · [发布流程源码](https://github.com/lizy-coding/agent-hub/blob/main/src/agent_hub/graphs/release_hosting.py) · [四端构建记录](https://github.com/lizy-coding/flutter_forge/actions/runs/50505909057)

## 其他项目

**[gcode_core](https://github.com/lizy-coding/gcode_core)**　做工业软件时，我经常需要把屏幕上的一段刀路追溯到源文件中的某一行。这个库把 G-code 逐行解析、播放进度和 Flutter GPU 绘制串在一起。[在线试解析](https://lizy-coding.github.io/flutter_forge/#/gcode-visualizer)

<p align="center">
  <img width="78%" src="assets/forge-spatial.gif" alt="Flutter Forge 的 G-code 空间实验，在立体、俯视、正视和侧视之间切换">
</p>

**[BoundaryLens](https://github.com/lizy-coding/BoundaryLens)**　我把 Dart 模块的依赖方向和公共入口写成静态检查规则，在 IntelliJ IDEA 和命令行里定位越界引用。

<details>
<summary>查看 IDE 中的依赖越界和定时器检查截图</summary>

<p align="center">
  <img width="49%" alt="IDEA 中的越界依赖提示" src="assets/boundarylens_boundary_error.png">
  <img width="49%" alt="IDEA 中的定时器规则提示" src="assets/boundarylens_timer_warning.png">
</p>

[最小示例](https://github.com/lizy-coding/BoundaryLens/blob/main/idea-plugin/examples/module_boundary/README.md) · [下载](https://github.com/lizy-coding/BoundaryLens/releases)

</details>

**[flutter_battery](https://github.com/lizy-coding/flutter_battery)**　我在这个插件里把一次性查询和持续监听分开。查询电量用 `MethodChannel`，监听状态变化用 `EventChannel`。

业余也在折腾 ESP32 和桌面机器人，尝试把语音指令、Agent 工具调用和设备反馈接起来。

## ✍️ 技术笔记

- [Flutter Channel 双通道调用实战](https://github.com/lizy-coding/blog_documents/blob/main/%E4%B8%80%E7%AE%AD%E5%8F%8C%E9%9B%95%20%E2%80%94%E2%80%94%20Flutter%20Channel%20%E5%8F%8C%E9%80%9A%E9%81%93%E8%B0%83%E7%94%A8%E5%AE%9E%E6%88%98.md) · [Stream 与事件总线对比](https://github.com/lizy-coding/blog_documents/blob/main/%E5%B1%82%E6%AC%A1%E9%80%92%E8%BF%9B%E2%80%94%E2%80%94Stream%E4%B8%8E%E4%BA%8B%E4%BB%B6%E6%80%BB%E7%BA%BF%E5%AF%B9%E6%AF%94.md)
- [Dio 长连接 RST 排查](https://github.com/lizy-coding/blog_documents/blob/main/%E7%9B%B4%E4%B8%8A%E4%B9%9D%E5%A4%A9%E2%80%94%E2%80%94Dio%20%E9%95%BF%E9%93%BE%E6%8E%A5%20RST%20%E6%8E%92%E6%9F%A5%E5%A4%84%E7%90%86.md) · [Flutter 与嵌入式显示](https://github.com/lizy-coding/blog_documents/blob/main/%E6%AD%A6%E6%9E%97%E4%BA%89%E9%9C%B8%E2%80%94%E2%80%94Flutter%20%E5%B0%8F%E8%AF%95%E5%B5%8C%E5%85%A5%E5%BC%8F%E6%98%BE%E7%A4%BA%E9%A2%86%E5%9F%9F.md)

[更多笔记](https://github.com/lizy-coding/blog_documents) · [掘金](https://juejin.cn/user/2085122730895063/posts) · [zhenyu_li1998@163.com](mailto:zhenyu_li1998@163.com)
