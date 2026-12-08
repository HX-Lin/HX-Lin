<p align="center">
  <img src="./profile-banner.svg" width="860" alt="HX-Lin · Embodied AI &amp; Robotics">
</p>

我关注具身智能与机器人学习，主要做机械臂遥操作、运动学与仿真，以及机器人策略的数据处理与训练。

## 代表项目

### Box2AI Robotics · 团队项目

| 项目 | 我的贡献 |
| --- | --- |
| **[Box2Robot](https://github.com/box2ai-robotics/box2robot)** · 具身智能云端平台 | 为 GPU Worker 接入 [Diffusion Transformer](https://github.com/box2ai-robotics/box2robot/commit/5ca5b467613360174326e56eb5e4f255820021b5)，支持不同训练任务[复用已转换的 LeRobot 数据集](https://github.com/box2ai-robotics/box2robot/commit/cb1c977a9c0a5eff034d23f1259559e2b56b9711)；设计部署云端具身 Agent 推理与任务编排 Pipeline，推进云端数据采集、训练与在线推理平台适配 Pi-0 / Pi-0.5 / GR00T-N1.5 / LingBot 等主流 VLA 与世界模型。 |
| **[BoCon](https://github.com/box2ai-robotics/bocon)** · 通用具身遥操作手柄 | 承担底层 Linux 驱动及部分核心算法研发，完成遥操作数据采集与推理验证；围绕 ARX R5 + Quest 3 / MuJoCo 搭建标准化工业流水线数据采集与测评工作流。 |
| **[LeRobot Kinematics](https://github.com/box2ai-robotics/lerobot-kinematics)** · SO-100 机械臂运动学 | [贡献了逆运动学代码和 MuJoCo 仿真示例](https://github.com/box2ai-robotics/lerobot-kinematics/commit/9e4ac095aed829a08773a2427c54baaea5ca0f82)。 |
| **[JoyCon Robotics](https://github.com/box2ai-robotics/joycon-robotics)** · Joy-Con 遥操作 | [更新了 Nintendo HID 驱动的头文件兼容性](https://github.com/box2ai-robotics/joycon-robotics/commit/6f87e3b7055c1defd63d139df8b24c571825b938)，适配 Linux 6.12 的头文件变更。 |
| **工业机器人具身大模型平台** · 湖南省纵向项目 | 担任项目技术负责人，完成遥操作设备与工业焊接机械臂适配、多视角具身数据管线（Data Pipeline）与仿真测评搭建，并微调模仿学习与多模态 VLA 模型适配工业焊接工序。 |
| **17 自由度线驱灵巧手** · 硬件与力控研发 | 设计 17 路 ST3215 舵机线驱传动（单指 30 kg·cm）与电流矢量力矩反馈控制，基于 MediaPipe 手部骨架映射实现高精度手势跟踪与 Sim2Real 实时同步。 |

### 个人项目

<table>
  <tbody>
    <tr>
      <td align="center"><img src="./profile-iroha-desk.svg" width="88" alt=""></td>
      <td>
        <strong><a href="https://github.com/HX-Lin/iroha-desk">Iroha Desk</a></strong><br>
        在 Linux 桌面上运行的本地 3D 伙伴，把 VRM 角色、本地对话、语音和动作接在一起。<br>
        <code>Godot</code> <code>VRM</code> <code>Wayland</code>
      </td>
    </tr>
    <tr>
      <td align="center"><img src="./profile-iroha-motion-jepa.svg" width="88" alt=""></td>
      <td>
        <strong><a href="https://github.com/HX-Lin/iroha-motion-jepa">Motion JEPA</a></strong><br>
        Iroha Desk 的动作与表情模块，从模型训练、ONNX 导出到 CPU 实时推理。<br>
        <code>Python</code> <code>ONNX</code> <code>CPU inference</code>
      </td>
    </tr>
  </tbody>
</table>

## 正在探索

我想把遥操作采集、仿真验证和策略训练串起来，让同一批演示数据能复用，也让训练出的策略更容易在真机上验证。
