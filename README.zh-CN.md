<div align="center">

# RobotLearnLab

[English](README.md) · **简体中文**

**学习判断人形机器人为何跌倒，并用新证据确认恢复结果。**

[![CTAT](https://img.shields.io/badge/Tutor-CTAT_example_tracing-2563eb)](FinalBRDs/recovery-from-fall-v10.brd)
[![许可证](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[学习闭环](#the-learning-loop) · [恢复策略](#recovery-policy) · [在 CTAT 中运行](#run-in-ctat) · [可选 AI 侧栏](#optional-robot-digital-twin) · [边界与文件](#boundaries-and-repository-files)

</div>

让跌倒的人形机器人重新站起来听上去很简单，真正上手时却常遇到两种麻烦：肉眼看到的姿态和传感器读数不一致，或者起立后因为陀螺仪积分漂移，机器人明明站稳了，俯仰角却不再精确回到零度。RobotLearnLab 是一套浏览器端的机器人导学课程，训练学生把姿态观察与 ROS IMU 俯仰角数据结合起来，判断机器人是前摔还是后摔、挑出对应的起立动作，并在动作完成后用站立容差区间而不是单一数值去确认恢复是否安全。

本项目为 **CMU 2026 LearnLab Summer School 的 Intelligent Tutoring System（ITS）方向**开发，由确定性的 CMU CTAT 示例追踪行为图和可选的生成式 AI「机器人数字孪生」侧栏组成。所有评分、分步提示与进度控制都由行为图完成，AI 侧栏只负责用自然语言答疑，不干预课程流程，也不会向实体机器人发指令。

> [!IMPORTANT]
> 本项目是教学原型，而非自主跌倒恢复控制器。课程里的俯仰角阈值与动作映射仅适用于本教学案例，不能直接套用到其他机型；实际操作实体机器人需要现场监护、保护支架和开阔场地。

[机器人教学里，怎样让学生学会核对传感器读数？](https://yuzhang-zhong.github.io/RobotLearnLab/zh/)

[恢复后必须刚好归零吗？](https://yuzhang-zhong.github.io/RobotLearnLab/zh/#drift) 本课模拟的站立区间含 −20° 至 +20°。新读数 +12° 落在区间内，+21° 在区间外。数值只用于此练习，模拟恢复后要重新读取。

<a id="the-learning-loop"></a>
## 学习闭环

<p align="center"><img src="HTML/Assets/ainex-robot.png" width="160" alt="教学界面中使用的 AINEX 人形机器人素材" /></p>
<p align="center"><sub>课程界面自带的 AINEX 机器人素材图，非实时仿真截图。</sub></p>

![概念学习流程：姿态与冻结的 IMU 证据，经过分类、黑板状态和恢复动作选择，再检查是否回到站立区间](docs/learning-flow.svg)

十道题训练的是一套完整闭环：**证据 -> 解释 -> 动作 -> 新证据**，避免学生只靠死记动作文件名作答。五种视觉姿态与五个 IMU 俯仰角区间交叉组合，既能反馈判断一致的情形，也能在视觉直觉和传感器读数冲突时及时提示。

内置的[行为图](FinalBRDs/recovery-from-fall-v10.brd)包含 **75 个节点、150 条边和 125 条完整正确路径**。这些数字描述课程逻辑结构，并非课堂实测学习增益或用户实验结果。

<details>
<summary>展开查看全部十个步骤</summary>

1. 观察并分类机器人的当前姿态。
2. 确认 IMU 是检测跌倒的核心传感器。
3. 使用 `rostopic echo /imu_gui` 查看实时 IMU 数据流。
4. 依据 Y 轴俯仰角区分前摔和后摔。
5. 记录一份冻结的传感器快照。
6. 将俯仰角区间映射到对应机器人状态。
7. 选定 `robot_state` 黑板键。
8. 把推理出的状态写入黑板。
9. 选择匹配的起立恢复动作。
10. 重新读取状态，按站立容差区间确认恢复，而不是要求数值精确回到初始值。

</details>

<a id="recovery-policy"></a>
## 恢复策略

| Y 轴俯仰角 | 解释状态 | 恢复动作 |
| --- | --- | --- |
| `Y <= -90°` | `fall_front` | `recline_to_stand.d6a` |
| `-90° < Y < -20°` | `leaning_forward` | 不执行动作 |
| `-20° <= Y <= 20°` | `stand` | 不执行动作 |
| `20° < Y < 90°` | `leaning_backward` | 不执行动作 |
| `Y >= 90°` | `fall_back` | `lie_to_stand.d6a` |

由于跌倒与起立过程会带来 IMU 积分漂移，课程用 `-20° <= Y <= 20°` 的站立容差区间结合新读取的传感器证据确认恢复，不要求读数严丝合缝回到 `0°` 或初始值。

<a id="run-in-ctat"></a>
## 在 CTAT 中运行

无需 Node.js 构建或安装依赖，只要准备好 CTAT Authoring Tools 并保证网络能访问引用的 CTAT CDN 脚本和 Google Fonts：

```bash
git clone https://github.com/yuzhang-zhong/RobotLearnLab.git
cd RobotLearnLab
```

1. 保持 `HTML/` 与 `FinalBRDs/` 位于仓库根目录同级。
2. 将 V10 教学包作为新项目导入 [CTAT Authoring Tools](https://github.com/CMUCTAT/CTAT/wiki)。
3. 打开 `HTML/recovery-from-fall-v10.html`。
4. 从姿态观察题开始，卡住时点击 **Hint** 获取更具体的提示；AI 侧栏保持未连接即可完成全部课程。

页面显式绑定到 `../FinalBRDs/recovery-from-fall-v10.brd`，避免旧版 `question_file` 参数悄悄加载老课程。脱离 CTAT 直接打开 HTML 无法运行完整的导学判定逻辑。

<a id="optional-robot-digital-twin"></a>
## 可选机器人数字孪生

右侧栏可选接入 OpenAI Responses API，用通俗语言解释 IMU 阈值、ROS 命令、陀螺仪漂移和恢复推理：

1. 仅在私人本地测试环境下打开课程页面。
2. 在密码输入框粘贴 OpenAI 项目 API key。
3. 按需调整模型名称（默认 `gpt-4o-mini`）。
4. 点击 **Connect** 后即可提问。

调用模型可能产生费用，仓库不附带任何 API key。输入的密钥只暂存在当前页面的 JavaScript 内存中，不会写盘或存入 `localStorage`。

> [!WARNING]
> 浏览器直连 API 仅适合个人本地测试。班级共享或正式部署请改用后端代理，避免学生接触或泄露可复用密钥，并确保宿主 CSP 与防火墙允许访问 `https://api.openai.com`。

<a id="boundaries-and-repository-files"></a>
## 边界与仓库文件

- 不含内置传感器适配器：HTML/BRD 课程不会自动从外部 Robot Sensor Viewer 拉取冻结快照；学生输入的 Y 值决定行为图分支，如需严格校验 X/Z 数值，需要外部适配器将数据送入 CTAT。
- CTAT 主课程不依赖 OpenAI key；启用 AI 答疑为可选项，需要网络、可用模型与配额。
- 页面内存暂存密钥不适用于多人共享环境，公开授课请通过服务端代理转发，切勿把密钥写入仓库、日志或截图。

<details>
<summary>仓库文件与技术构成</summary>

- [`HTML/recovery-from-fall-v10.html`](HTML/recovery-from-fall-v10.html)：原生 HTML 课程页与 CTAT 初始化。
- [`HTML/Assets/recovery-from-fall-styles-v10.css`](HTML/Assets/recovery-from-fall-styles-v10.css)：页面布局与样式。
- [`HTML/Assets/robot-digital-twin-v10.js`](HTML/Assets/robot-digital-twin-v10.js)：可选 OpenAI Responses API 客户端（默认 `gpt-4o-mini`）。
- [`FinalBRDs/recovery-from-fall-v10.brd`](FinalBRDs/recovery-from-fall-v10.brd)：CTAT 示例追踪行为图。
- [`README.txt`](README.txt)：教学包说明、V10 组件约定与兼容性记录。

课程使用 `rostopic echo /imu_gui` 作为 ROS 观测命令。整个 HTML/CSS/JS 包无需构建步骤，专有字体二进制文件已移除并改用网络字体回退。

</details>

<a id="team"></a>
## 团队、致谢与许可

由 **Yuzhang Zhong**、**Xingyu Zheng** 和 **Yixin Zhang** 为 CMU 2026 LearnLab Summer School 的 ITS 方向共同开发。

致谢：[CMU Cognitive Tutor Authoring Tools（CTAT）](https://github.com/CMUCTAT/CTAT)、AINEX 人形机器人平台，以及用于可选数字孪生侧栏的 OpenAI Responses API。

本项目采用 [MIT 许可证](LICENSE)。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 AI 智能体、人机交互与教学系统项目：

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)（EMNLP 2026）：GUI 与网页智能体同任务执行轨迹分叉对比可视化工具。
- [RewindAI-release](https://github.com/yuzhang-zhong/RewindAI-release)（UIST 2026）：可检查、可修订的个人经历 AI 数字分身与校园社交决策反思系统。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带 HMAC 人工审批门控与防日志注入的 Qwen + MCP AI SRE 控制台。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章循证分级的人际关系与沟通指南及在线检索应用。
