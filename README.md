<div align="center">

# RobotLearnLab

**English** · [简体中文](README.zh-CN.md)

**Learn to diagnose a humanoid robot's fall and verify its recovery.**

[![CTAT](https://img.shields.io/badge/Tutor-CTAT_example_tracing-2563eb)](FinalBRDs/recovery-from-fall-v10.brd)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[The learning loop](#the-learning-loop) · [Recovery policy](#recovery-policy) · [Run in CTAT](#run-in-ctat) · [Optional AI sidebar](#optional-robot-digital-twin) · [Boundaries](#boundaries-and-repository-files)

</div>

Getting a fallen humanoid robot back on its feet sounds straightforward until visual posture and sensor readings disagree, or gyroscope drift leaves an upright robot reporting a non-zero angle. RobotLearnLab is a browser-based robotics lesson that teaches students to read posture and ROS IMU pitch evidence together, decide whether the robot fell forward or backward, choose the matching stand-up motion, and verify recovery with a standing tolerance band instead of trusting a single number after sensor drift.

Built for the **Intelligent Tutoring System (ITS) track at the CMU 2026 LearnLab Summer School**, the lesson pairs a deterministic CMU CTAT example-tracing behavior graph with an optional generative-AI "robot digital twin" sidebar. The behavior graph handles all grading, hints, and progression; the AI sidebar only answers conceptual questions and never controls lesson flow or commands a physical robot.

> [!IMPORTANT]
> This is a supervised teaching prototype, not an autonomous fall-recovery controller. Its pitch thresholds and motion mappings belong to this lesson and are not universal safety limits for other robots. Any work with physical hardware needs supervision, mechanical support, and a clear workspace.

[How can a robotics tutor teach students to question a sensor reading?](https://yuzhang-zhong.github.io/RobotLearnLab/)

[Must the final pitch be exactly zero?](https://yuzhang-zhong.github.io/RobotLearnLab/#drift) In this teaching example, the standing band includes −20° through +20°. A fresh reading of +12° falls inside it and +21° falls outside. These boundaries belong only to the simulation. Check a new reading after the simulated recovery.

## The learning loop

<p align="center"><img src="HTML/Assets/ainex-robot.png" width="160" alt="AINEX humanoid robot asset included in the tutoring interface" /></p>
<p align="center"><sub>AINEX robot asset from the tutor interface (illustrative asset, not a live simulation screenshot).</sub></p>

![Conceptual learning flow from pose and frozen IMU evidence to classification, blackboard state, recovery choice, and standing-band verification](docs/learning-flow.svg)

Ten questions drill one loop: **evidence -> interpretation -> action -> fresh evidence**, instead of memorizing motion filenames. Crossing five visual poses with five IMU pitch bands lets the tutor catch both agreement and conflict whenever a student's first visual guess clashes with sensor data.

The bundled [behavior graph](FinalBRDs/recovery-from-fall-v10.brd) contains **75 nodes, 150 edges, and 125 complete correct paths**. Those counts describe the graph structure itself, not classroom learning gains or a user-study result.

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

Because IMU integration drift shifts readings after a fall and stand-up cycle, safe recovery is verified against the standing band (`-20° <= Y <= 20°`) using fresh sensor evidence instead of expecting an exact return to `0°` or the starting value.

## Run in CTAT

No Node.js build or package install is required. You need CTAT Authoring Tools and internet access for the referenced CTAT CDN scripts and Google Fonts.

```bash
git clone https://github.com/yuzhang-zhong/RobotLearnLab.git
cd RobotLearnLab
```

1. Keep `HTML/` and `FinalBRDs/` side by side at the repository root.
2. Import the V10 package as a new project in [CTAT Authoring Tools](https://github.com/CMUCTAT/CTAT/wiki).
3. Open `HTML/recovery-from-fall-v10.html`.
4. Start with the pose observation step and click **Hint** whenever you want more specific guidance. The AI sidebar can stay disconnected.

The page hard-binds to `../FinalBRDs/recovery-from-fall-v10.brd`, so an old `question_file` query parameter cannot load an earlier lesson. Opening the HTML file outside CTAT will not run the full tutor logic.

## Optional Robot Digital Twin

The right-hand sidebar can call the OpenAI Responses API to explain IMU thresholds, ROS commands, drift, and recovery reasoning in plain language:

1. Open the tutor page in a private local test environment.
2. Paste an OpenAI project API key into the password box.
3. Adjust the model name if needed (defaults to `gpt-4o-mini`).
4. Click **Connect**, then ask a question.

API calls may incur charges, and no API key ships with this repository. The entered key stays in page-session JavaScript memory only and is never written to disk or `localStorage`.

> [!WARNING]
> Direct browser-to-API requests are meant for private local testing only. For any classroom or shared deployment, route calls through a backend proxy so students never hold or expose a reusable key, and make sure your host CSP and firewall allow HTTPS traffic to `https://api.openai.com`.

## Boundaries and repository files

- No bundled sensor adapter: the HTML/BRD lesson does not automatically pull frozen snapshots from an external Robot Sensor Viewer. The student's Y value selects the graph branch, while enforcing exact X/Z equality requires an external adapter feeding values into CTAT.
- The CTAT lesson works completely without an OpenAI key; AI explanations are optional and require network access, an enabled model, and quota.
- Browser-memory key storage is not a production secret design; use a server-side proxy for shared classes and keep keys out of repos, logs, and screenshots.

<details>
<summary>Repository files and stack</summary>

- [`HTML/recovery-from-fall-v10.html`](HTML/recovery-from-fall-v10.html): vanilla HTML lesson and CTAT bootstrap.
- [`HTML/Assets/recovery-from-fall-styles-v10.css`](HTML/Assets/recovery-from-fall-styles-v10.css): tutor layout and styles.
- [`HTML/Assets/robot-digital-twin-v10.js`](HTML/Assets/robot-digital-twin-v10.js): optional OpenAI Responses API client (defaults to `gpt-4o-mini`).
- [`FinalBRDs/recovery-from-fall-v10.brd`](FinalBRDs/recovery-from-fall-v10.brd): CTAT example-tracing behavior graph.
- [`README.txt`](README.txt): package notes, V10 component contracts, and compatibility reference.

The lesson references ROS via `rostopic echo /imu_gui`. The HTML/CSS/JS bundle needs no build step, and proprietary font binaries are omitted in favor of web-font fallbacks.

</details>

## Team, acknowledgments, and license

Built by **Yuzhang Zhong**, **Xingyu Zheng**, and **Yixin Zhang** for the ITS track at the CMU 2026 LearnLab Summer School.

Acknowledgments: [CMU Cognitive Tutor Authoring Tools (CTAT)](https://github.com/CMUCTAT/CTAT), the AINEX humanoid robot platform, and the OpenAI Responses API for the optional digital-twin sidebar.

Licensed under the [MIT License](LICENSE).

## Related projects

More AI agent, HCI, and educational systems projects by [Yuzhang Zhong](https://github.com/yuzhang-zhong):

- [TraceFork](https://github.com/yuzhang-zhong/TraceFork) (EMNLP 2026): Branching-tree inspector for comparing same-task GUI and web agent runs.
- [RewindAI-release](https://github.com/yuzhang-zhong/RewindAI-release) (UIST 2026): Inspectable, editable autobiographical AI clones for reflective social decisions.
- [runbookpilot](https://github.com/yuzhang-zhong/runbookpilot): Safety-gated Qwen + MCP AI SRE console with human-approved remediation.
- [HowToGetAlong](https://github.com/yuzhang-zhong/HowToGetAlong): Evidence-informed 18-chapter interpersonal relationship and communication handbook and web app.
