<p align="center">
  <img src="./profile-banner.svg" width="860" alt="HX-Lin · Linux · Local AI · Real-time 3D">
</p>

我在 Linux 上做本地 AI 和 3D 交互：把对话、语音和动作接进桌面角色，也做一些让 Linux 更好用的小工具。

## 代表项目

### Box2AI Robotics · 团队项目

| 项目 | 我的公开贡献 |
| --- | --- |
| **[Box2Robot](https://github.com/box2ai-robotics/box2robot)** · 具身 AI 平台 | 为 GPU Worker 接入 [Diffusion Transformer](https://github.com/box2ai-robotics/box2robot/commit/5ca5b467613360174326e56eb5e4f255820021b5)，并让不同训练任务[复用已转换的 LeRobot 数据集](https://github.com/box2ai-robotics/box2robot/commit/cb1c977a9c0a5eff034d23f1259559e2b56b9711)。 |
| **[LeRobot Kinematics](https://github.com/box2ai-robotics/lerobot-kinematics)** · SO-100 机械臂运动学 | [贡献了逆运动学代码和 MuJoCo 仿真示例](https://github.com/box2ai-robotics/lerobot-kinematics/commit/9e4ac095aed829a08773a2427c54baaea5ca0f82)。 |
| **[JoyCon Robotics](https://github.com/box2ai-robotics/joycon-robotics)** · Joy-Con 遥操作 | [更新了 Nintendo HID 驱动的头文件兼容性](https://github.com/box2ai-robotics/joycon-robotics/commit/6f87e3b7055c1defd63d139df8b24c571825b938)，适配 Linux 6.12 的头文件变更。 |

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
    <tr>
      <td align="center"><img src="./profile-ksa-zhhans-linux.svg" width="88" alt=""></td>
      <td>
        <strong><a href="https://github.com/HX-Lin/KSA-ZhHans-Linux">KSA 简体中文 · Linux</a></strong><br>
        为原生 Linux 版 KSA 适配的简体中文本地化项目。<br>
        <code>Linux</code> <code>Localization</code>
      </td>
    </tr>
  </tbody>
</table>

## 正在探索

怎样让角色的动作和表情在 CPU 上实时跑起来，同时把模型训练和桌面运行分开？目前通过 [Iroha Desk](https://github.com/HX-Lin/iroha-desk) 和 [Motion JEPA](https://github.com/HX-Lin/iroha-motion-jepa) 把这两部分接起来。
