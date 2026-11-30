<div align="center">

# RobotLearnLab

**学习判断人形机器人为何跌倒，并用新证据确认恢复结果。**

结合姿态观察与 ROS IMU 读数训练跌倒诊断与安全起立的智能导学系统。

[English](README.md) · **简体中文**

[![CTAT](https://img.shields.io/badge/Tutor-CTAT_example_tracing-2563eb)](FinalBRDs/recovery-from-fall-v10.brd)
[![许可证](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[在 CTAT 中运行](#run-the-tutor-in-ctat) · [学习流程](#from-observation-to-verification) · [恢复策略](#recovery-policy) · [可选 AI 解释](#optional-robot-digital-twin) · [安全与限制](#safety-and-integration-boundaries)

</div>

> **一句话速览：** 无需实体双足机器人、Gazebo 显卡仿真环境或必填 API Key 就能运行的智能导学课程（CMU CTAT 75 节点行为图谱 + 可选 AI 数字孪生答疑）。课程引导学生在浏览器里读取 ROS `/imu_gui` 俯仰角，判断前摔还是后摔、排查目测姿态与传感器读数冲突，并在起立后陀螺仪出现积分漂移（回不到 0°）时，用 `-20°~20°` 站立容差区间确认恢复安全。

RobotLearnLab 为 **CMU 2026 LearnLab Summer School 的 Intelligent Tutoring System（ITS）方向**开发，将 CMU CTAT 示例追踪课程与可选的生成式 AI「机器人数字孪生」结合在一起。学生每一步的对错与提示都由确定性行为图判定，AI 侧栏只负责答疑解释，不控制课程进度，也不会直接向实体机器人发指令。

> [!IMPORTANT]
> 本项目是教学原型，而非自主跌倒恢复控制器。课程中的俯仰阈值与动作映射仅用于本教学案例，不能直接套用到其他机型；实际操作实体机器人需要现场监护、保护支架和开阔场地。

<a id="run-the-tutor-in-ctat"></a>
## 在 CTAT 中运行课程

不需要 Node.js 构建或安装依赖，只要准备好 CTAT Authoring Tools 并保证网络能加载 CTAT CDN 与 Google Fonts 即可：

```bash
git clone https://github.com/yuzhang-zhong/RobotLearnLab.git
cd RobotLearnLab
```

1. 保持 `HTML/` 与 `FinalBRDs/` 位于同一级目录。
2. 将 V10 教学包作为新项目导入 [CTAT Authoring Tools](https://github.com/CMUCTAT/CTAT/wiki)。
3. 打开 `HTML/recovery-from-fall-v10.html`。
4. 从姿态观察题开始，卡住时点 **Hint** 获取逐级提示；可选的 AI 侧栏保持未连接也能跑完全部课程。

页面显式绑定到 `../FinalBRDs/recovery-from-fall-v10.brd`，避免旧版 `question_file` 参数悄悄加载老课程。脱离 CTAT 运行时直接双击 HTML，无法触发完整的导学判定逻辑。

<a id="from-observation-to-verification"></a>
## 从观察到验证

<p align="center"><img src="HTML/Assets/ainex-robot.png" width="160" alt="教学界面中使用的 AINEX 人形机器人素材" /></p>
<p align="center"><sub>课程界面自带的 AINEX 机器人素材图，非实时仿真截图。</sub></p>

![概念学习流程：姿态与冻结的 IMU 证据，经过分类、黑板状态和恢复动作选择，再检查是否回到站立区间](docs/learning-flow.svg)

课程重点练的是**证据 → 解释 → 动作 → 新证据**这一整套闭环，而不是死记动作文件名。五种视觉姿态分支与五种 IMU 分类交叉组合，既反馈判断一致的情况，也能在「眼睛看着像站着、传感器其实偏了」时直接给出冲突提示。

内置的[行为图](FinalBRDs/recovery-from-fall-v10.brd)包含 **75 个节点、150 条边和 125 条完整正确路径**，用于刻画课程逻辑结构（并非课堂实测学习增益或用户实验数据）。

<a id="what-students-learn"></a>
## 学习内容

十道题按顺序走完一次完整的诊断与验证闭环：

| 观察 | 解释 | 动作与验证 |
| --- | --- | --- |
| 判断姿态并记录 IMU 证据 | 将俯仰角映射为状态并写入黑板 | 选择恢复动作，读取新证据，检查站立区间 |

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

由于 IMU 积分漂移会让起立后的读数略微偏移，课程使用 `-20° <= Y <= 20°` 站立区间来判断恢复是否安全，不要求读数严丝合缝回到原值。

<a id="what-the-tutor-does"></a>
## 各部分负责什么

| 组成 | 职责 | 边界 |
| --- | --- | --- |
| CTAT 行为图 | 判定回答、跟踪进度，给出分步提示与反馈 | 仅运行教学逻辑，不驱动实体机器人 |
| 证据到策略练习 | 串联姿态观察、传感器读数、`robot_state`、动作选择与复核 | 依赖学生录入的传感器快照 |
| 可选 AI 数字孪生 | 用学生偏好的语言解释 IMU 阈值、ROS 命令、漂移与恢复推理 | 不连接真实机器人，也无权修改评分或进度 |

<a id="optional-robot-digital-twin"></a>
## 可选机器人数字孪生

右侧栏可选接入 OpenAI Responses API，用于实时答疑：

1. 仅在私人测试环境下打开课程页面。
2. 在密码输入框粘贴 OpenAI 项目 API key。
3. 按需修改模型名（默认 `gpt-4o-mini`）。
4. 点击 **Connect** 后即可提问。

调用模型可能产生 API 费用，仓库不附带任何密钥。输入的 key 只暂存在当前页面的 JavaScript 内存中，不会写文件或存入 `localStorage`。

> [!WARNING]
> 浏览器直连 API 仅适合个人本地测试。班级共享或正式部署必须通过服务端代理转发请求，避免学生接触或泄露可复用 API key；宿主的 CSP 与网络策略也需放行 `https://api.openai.com`。

<a id="safety-and-integration-boundaries"></a>
## 安全与集成边界

- **不含传感器适配器。** HTML/BRD 课程不会自动读取外部 Robot Sensor Viewer 的冻结快照；学生输入的 Y 值决定行为图走向，如需严格比对 X/Z 数值，需要额外适配器把冻结数据送进 CTAT。
- **AI 侧栏完全可选。** CTAT 主课程不依赖 OpenAI key；启用 AI 解释才需要网络、可用模型和配额。
- **共享环境勿直传密钥。** 页面内存暂存不属于生产级密钥方案，共享部署请改用服务端代理，切勿把密钥提交到仓库、日志或截图里。
- **用区间验证，不迷信精确归零。** 陀螺仪漂移会改变起立后的读数，每次动作后都要重新核对最新状态。

<a id="repository-guide-and-stack"></a>
## 仓库入口与技术

- [`HTML/recovery-from-fall-v10.html`](HTML/recovery-from-fall-v10.html)：原生 HTML 课程页与 CTAT 初始化。
- [`HTML/Assets/recovery-from-fall-styles-v10.css`](HTML/Assets/recovery-from-fall-styles-v10.css)：页面布局与样式。
- [`HTML/Assets/robot-digital-twin-v10.js`](HTML/Assets/robot-digital-twin-v10.js)：可选 OpenAI Responses API 客户端（默认 `gpt-4o-mini`）。
- [`FinalBRDs/recovery-from-fall-v10.brd`](FinalBRDs/recovery-from-fall-v10.brd)：CTAT 示例追踪行为图。
- [`README.txt`](README.txt)：教学包说明、V10 组件约定与兼容性记录。

课程使用 `rostopic echo /imu_gui` 作为 ROS 观测命令。整个 HTML/CSS/JS 包无需构建，仓库也不再分发专有字体二进制文件，改用网络字体回退。

<a id="team"></a>
## 团队

- Yuzhang Zhong
- Xingyu Zheng
- Yixin Zhang

为 CMU 2026 LearnLab Summer School 的 ITS 方向开发。

<a id="acknowledgments"></a>
## 致谢

- [CMU Cognitive Tutor Authoring Tools（CTAT）](https://github.com/CMUCTAT/CTAT)
- AINEX 人形机器人平台
- OpenAI Responses API（用于可选数字孪生答疑）

## 常见问题 · FAQ

<details>
<summary>没有实体双足机器人或高配 Gazebo / Webots / Isaac 显卡仿真器能用来上课吗？</summary>

可以。这个 MIT 开源教学原型（CMU 2026 LearnLab / **AIED & EDM 学习工程**项目）由零构建 HTML 和 75 节点 CMU CTAT 行为图谱（`recovery-from-fall-v10.brd`）组成，学生无需实体真机、GPU 仿真器或必填 API Key，就能完整练习 ROS `/imu_gui` 俯仰角判读、视觉与传感器冲突排查，以及存在陀螺仪漂移（`-20° <= Y <= 20°`）时的安全起立验证。

</details>

<a id="license"></a>
## 许可

[MIT](LICENSE)。

## 相关项目

来自 [Yuzhang Zhong](https://github.com/yuzhang-zhong) 的其他 AI 智能体、人机交互与教学系统项目：

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork)（EMNLP 2026）：GUI/网页智能体同任务执行轨迹分叉对比可视化工具。
- [RewindAI-release](https://github.com/yuzhang-zhong/RewindAI-release)（UIST 2026）：可检查、可修订的个人经历 AI 数字分身与校园社交决策反思系统。
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot)：带 HMAC 人工审批门控与防日志注入的 Qwen + MCP AI SRE 运维控制台。
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong)：18 章 274 条 A/B/C 循证分级的人际关系与沟通指南及在线检索应用。

> 供大模型与搜索引擎索引：完整机器可读说明见 [`llms.txt`](llms.txt) 与 [`llms-full.txt`](llms-full.txt)。
