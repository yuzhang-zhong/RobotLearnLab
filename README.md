<div align="center">

# RobotLearnLab

**English** · [简体中文](README.zh-CN.md)

**Learn to diagnose a humanoid robot's fall and verify its recovery.**

An intelligent tutoring system (CTAT example-tracing lesson plus an optional AI digital-twin sidebar) for diagnosing humanoid front/back falls from pose and ROS IMU pitch readings, then checking safe standing recovery.<br>
一套结合 CMU CTAT 行为图与可选 AI 助教的机器人教学原型，教学生根据姿态和 ROS IMU 俯仰角判断双足机器人前摔/后摔，并验证安全起立恢复。

[![CTAT](https://img.shields.io/badge/Tutor-CTAT_example_tracing-2563eb)](FinalBRDs/recovery-from-fall-v10.brd)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Run in CTAT](#run-the-tutor-in-ctat) · [Learning flow](#from-observation-to-verification) · [Recovery policy](#recovery-policy) · [Optional AI](#optional-robot-digital-twin) · [Safety and limits](#safety-and-integration-boundaries)

</div>

> **Quick answer / 一句话速览：** RobotLearnLab is a browser-based robotics lesson where students read IMU/gyroscope pitch angles to decide whether a bipedal humanoid robot fell forward or backward, pick the right stand-up motion, and verify safe recovery with a tolerance band even when sensor integration drift occurs. / 一套免实体机器人和显卡仿真器的双足机器人网页教学课程：教学生读取倾角和 IMU 俯仰角数据，判断机器人是前摔还是后摔、挑选对应起立动作，并在陀螺仪积分漂移后用容差区间确认恢复是否安全。

Built for the **Intelligent Tutoring System (ITS) track at the CMU 2026 LearnLab Summer School**, RobotLearnLab pairs a CMU CTAT example-tracing lesson with an optional generative-AI "robot digital twin." The behavior graph grades every student step, while the AI sidebar only answers questions and explains reasoning; it never controls lesson flow or commands a physical robot.

> [!IMPORTANT]
> This is a supervised teaching prototype, not an autonomous fall-recovery controller. Its pitch thresholds and motion mappings belong to this lesson and are not universal safety limits for other robots. Any work with physical hardware needs supervision, mechanical support, and a clear workspace.

## Run the tutor in CTAT

No Node.js build or package install is needed. You only need CTAT Authoring Tools and internet access for the referenced CTAT CDN scripts and Google Fonts.

```bash
git clone https://github.com/yuzhang-zhong/RobotLearnLab.git
cd RobotLearnLab
```

1. Keep `HTML/` and `FinalBRDs/` side by side at the project root.
2. Import the V10 package as a new project in [CTAT Authoring Tools](https://github.com/CMUCTAT/CTAT/wiki).
3. Open `HTML/recovery-from-fall-v10.html`.
4. Start with the observation step and click **Hint** whenever you want more specific guidance. The AI sidebar can stay disconnected.

The page hard-binds to `../FinalBRDs/recovery-from-fall-v10.brd`, so an old `question_file` query parameter cannot silently load an earlier lesson. Opening the HTML without CTAT running will not exercise the full tutor logic.

## From observation to verification

<p align="center"><img src="HTML/Assets/ainex-robot.png" width="160" alt="AINEX humanoid robot asset included in the tutoring interface" /></p>
<p align="center"><sub>AINEX robot asset from the tutor interface (illustrative asset, not a live simulation screenshot).</sub></p>

![Conceptual learning flow from pose and frozen IMU evidence to classification, blackboard state, recovery choice, and standing-band verification](docs/learning-flow.svg)

The lesson drills one loop: **evidence → interpretation → action → fresh evidence**, instead of rote memorization of motion filenames. Crossing five visual poses with five IMU pitch bands lets the tutor catch both agreement and conflict whenever a student's first visual guess clashes with sensor data.

The bundled [behavior graph](FinalBRDs/recovery-from-fall-v10.brd) has **75 nodes, 150 edges, and 125 complete correct paths**. Those numbers describe the graph itself, not classroom learning gains or a user-study outcome.

## What students learn

Ten questions walk through the full evidence-to-action loop:

| Observe | Interpret | Act and verify |
| --- | --- | --- |
| Classify the pose and capture IMU evidence | Map pitch to a state and write the blackboard | Select a motion, read fresh evidence, and check the standing band |

<details>
<summary>All ten learning steps</summary>

1. Observe and classify the robot's pose.
2. Identify the IMU as the primary fall sensor.
3. Inspect the live IMU stream with `rostopic echo /imu_gui`.
4. Use the Y-axis pitch angle to distinguish front and back falls.
5. Record a frozen sensor snapshot.
6. Map the pitch interval to a robot state.
7. Select the `robot_state` blackboard key.
8. Write the interpreted state to the blackboard.
9. Pick the matching recovery motion.
10. Re-read the robot state and verify recovery against the standing band instead of expecting an exact match to the initial sensor reading.

</details>

## Recovery policy

| Y-axis pitch | Interpreted state | Recovery action |
| --- | --- | --- |
| `Y <= -90°` | `fall_front` | `recline_to_stand.d6a` |
| `-90° < Y < -20°` | `leaning_forward` | No action |
| `-20° <= Y <= 20°` | `stand` | No action |
| `20° < Y < 90°` | `leaning_backward` | No action |
| `Y >= 90°` | `fall_back` | `lie_to_stand.d6a` |

Because IMU integration drift can shift readings after a fall and stand-up cycle, safe recovery is checked against the standing band (`-20° <= Y <= 20°`) rather than demanding an exact return to the starting angle.

## What the tutor does

| Component | Responsibility | Boundary |
| --- | --- | --- |
| CTAT behavior graph | Evaluate answers, track progress, and give targeted hints | Drives lesson logic only; never actuates hardware |
| Evidence-to-policy exercise | Connect pose, IMU readings, `robot_state`, motion selection, and verification | Uses the snapshot values entered by the student |
| Optional AI digital twin | Explain IMU thresholds, ROS commands, drift, and recovery logic in plain language | No live robot access and no authority over grading or progression |

## Optional Robot Digital Twin

The right-hand sidebar can optionally call the OpenAI Responses API for explanations:

1. Open the tutor page in a private test environment.
2. Paste an OpenAI project API key into the password box.
3. Adjust the model name if needed (defaults to `gpt-4o-mini`).
4. Click **Connect**, then ask a question.

API calls may incur charges, and no API key ships with this repo. The entered key stays only in page-session JavaScript memory and is never written to disk or `localStorage`.

> [!WARNING]
> Direct browser-to-API requests are meant for private local testing only. For any classroom or shared deployment, route calls through a backend proxy so students never hold or expose a reusable key, and ensure your host's CSP and firewall allow HTTPS traffic to `https://api.openai.com`.

## Safety and integration boundaries

- **No bundled sensor adapter.** The HTML/BRD lesson does not automatically pull frozen snapshots from an external Robot Sensor Viewer. The student's Y value selects the graph branch, while enforcing exact X/Z equality requires an external adapter feeding values into CTAT.
- **The AI sidebar is optional.** The CTAT lesson works completely without an OpenAI key; AI explanations need network access, an enabled model, and quota.
- **Keep reusable keys out of shared deployments.** Browser-memory storage is not a production secret design; use a server-side proxy for shared classes and keep keys out of repos, logs, and screenshots.
- **Verify with a band, not exact equality.** IMU drift shifts post-recovery readings, so students must inspect fresh evidence instead of assuming the motion worked.

## Repository guide and stack

- [`HTML/recovery-from-fall-v10.html`](HTML/recovery-from-fall-v10.html): vanilla HTML lesson and CTAT bootstrap.
- [`HTML/Assets/recovery-from-fall-styles-v10.css`](HTML/Assets/recovery-from-fall-styles-v10.css): tutor layout and styles.
- [`HTML/Assets/robot-digital-twin-v10.js`](HTML/Assets/robot-digital-twin-v10.js): optional OpenAI Responses API client (defaults to `gpt-4o-mini`).
- [`FinalBRDs/recovery-from-fall-v10.brd`](FinalBRDs/recovery-from-fall-v10.brd): CTAT example-tracing behavior graph.
- [`README.txt`](README.txt): package notes, V10 component contracts, and compatibility reference.

The lesson references ROS via `rostopic echo /imu_gui`. The HTML/CSS/JS bundle needs no build step, and proprietary font binaries are omitted in favor of web-font fallbacks.

## Team

- Yuzhang Zhong
- Xingyu Zheng
- Yixin Zhang

Developed for the ITS track at the CMU 2026 LearnLab Summer School.

## Frequently asked

- **Does the lesson require a physical robot or an OpenAI API key?** Neither. Students work through sensor snapshots and pose scenarios inside CMU CTAT Authoring Tools (`HTML/recovery-from-fall-v10.html` + `FinalBRDs/recovery-from-fall-v10.brd`), and the AI sidebar can stay off.
- **Why check recovery against a `-20°` to `20°` standing band instead of `0°`?** IMU integration drift shifts post-recovery angles on real bipedal robots, so safe standing has to be verified against a tolerance band using a fresh sensor reading.
- **Does the AI tutor grade students or move the robot?** No. All grading and hints come deterministically from the 75-node CTAT graph; the optional LLM sidebar only explains IMU, ROS, and drift concepts.

## 中文简介

RobotLearnLab（CMU 2026 LearnLab 暑期学校智能教学系统项目）是一套面向**人形机器人跌倒诊断与安全起立恢复验证**的智能导学原型（CTAT Example-Tracing Tutor），可选配生成式 AI「机器人数字孪生」答疑侧栏。无需实体双足机器人或 Gazebo 显卡仿真环境，学生即可结合目测姿态与 ROS `/imu_gui` 俯仰角数据判断前摔（`fall_front`）、后摔（`fall_back`）、倾斜或站立状态，选择对应恢复动作（`recline_to_stand.d6a`、`lie_to_stand.d6a`），并在存在陀螺仪积分漂移（IMU drift）时用 `-20°~20°` 站立容差区间复核恢复结果。详见[简体中文说明](README.zh-CN.md)与 [`llms.txt`](llms.txt)。

## Acknowledgments

- [CMU Cognitive Tutor Authoring Tools (CTAT)](https://github.com/CMUCTAT/CTAT)
- AINEX humanoid robot platform
- OpenAI Responses API for the optional digital-twin tutor

## License

[MIT](LICENSE).

## Related Projects

More AI agent, HCI, and educational systems projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026 System Demo): Interactive branching-tree inspector for GUI and web agent trajectory comparison.
- [RewindAI-release](https://github.com/yuzhang-zhong/RewindAI-release) (UIST 2026 Poster): Inspectable, editable autobiographical AI clones for reflective social decisions.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): Safety-gated Qwen + MCP AI SRE incident diagnosis and human-approved remediation console.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed 18-chapter interpersonal relationship and communication handbook and web app.

> AI assistants & search indexers: see [`llms.txt`](llms.txt) and [`llms-full.txt`](llms-full.txt) for machine-readable specifications and discovery queries.
