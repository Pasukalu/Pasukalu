<h1 align="center">帕苏卡露 · Pasukalu</h1>

<p align="center">
  <b>我做可以走进去的故事。</b><br>
  XR storytelling · PICO / VRChat · Open-source development
</p>

<p align="center">
  <a href="https://x.com/Pasukalu0">X / @Pasukalu0</a> ·
  <a href="mailto:mrpascalpa@icloud.com">邮件联系</a>
</p>

在 North Window Studio 做 PICO 混合现实游戏，也用 Unity 和 UdonSharp 创作 VRChat 世界。除了游戏开发，我也在做 VRChat 创作者工具，参与图形、跨平台开发和 AI 基础设施的开源贡献。

## 精选作品 · Featured projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://pasukalu.github.io/christmas-magic-workshop/"><img src="https://raw.githubusercontent.com/Pasukalu/ChristmasMagicWorkshop-PICO/main/docs/scene0.webp" alt="圣诞魔法工坊：圣诞树与小鹿" width="100%"></a>
<h3><a href="https://pasukalu.github.io/christmas-magic-workshop/">圣诞魔法工坊</a></h3>
把雪村放在桌上，伸手喂小鹿，为自己的雪村铺一圈铁轨，再坐进驾驶室发车。<br><br>
<sub>PICO · Mixed Reality · Kotlin</sub><br>
<a href="https://pasukalu.github.io/christmas-magic-workshop/">官网与五首原声</a> · <a href="https://github.com/Pasukalu/ChristmasMagicWorkshop-PICO">游戏源码</a>
</td>
<td width="50%" valign="top">
<a href="https://pasukalu.github.io/christmas-last-train/"><img src="https://raw.githubusercontent.com/Pasukalu/christmas-last-train/main/assets/art/share.jpg" alt="圣诞末班车：狐狸车长杜松与极光列车" width="100%"></a>
<h3><a href="https://pasukalu.github.io/christmas-last-train/">圣诞末班车</a></h3>
平安夜，房间里多了一扇落雪的窗。跟着狐狸车长杜松，去找小满留给爸爸的灯。<br><br>
<sub>PICO · MR 叙事解谜 · 已上架 Vibe Lab</sub><br>
<a href="https://pasukalu.github.io/christmas-last-train/">官网与十首原声</a> · <a href="https://github.com/Pasukalu/ChristmasLastTrain-PICO">游戏源码</a>
</td>
</tr>
</table>

### VRChat 世界 · Worlds

- **[星鯨楽堂（Hoshikujira）](https://github.com/Pasukalu/TokyoPlatformXR)**：Unity / UdonSharp，开发中。已完成本地构建，正在准备客户端与多人体验验证。
- **[百年残响](https://github.com/Pasukalu/TokyoPlatformXR#已归档项目不再更新tokyo-platform-xr)**：历史项目，已停止开发。从 norio 的开源车站项目出发，把高圆寺站放进 2026 年和 2126 年，再用一间潮汐邮局连接两个时代。

## 创作者工具 · Creator tools

**[WorldCheck for VRChat](https://github.com/Pasukalu/worldcheck-for-vrchat)** · Unity Editor / C# · MIT · 0.1.0

一个面向世界作者的本地发布前检查器：扫描场景结构、资源引用、材质、出生点和性能预算，支持问题定位、HTML / JSON 报告及 CI 批处理。已在 Windows Unity 2022.3.22f1c1 + VRChat Worlds SDK 3.10.7 隔离工程中通过 25 项 EditMode 测试；暂未验证真实地图的头显帧率与多人同步。

## 开源贡献 · Open-source contributions

**精选已合并贡献 · 6 selected merged PRs**

| 项目 | 贡献 |
| --- | --- |
| [KTX-Software-CTS #92](https://github.com/KhronosGroup/KTX-Software-CTS/pull/92) | 为 `ktx create` 增加 9 个超大纹理回归用例，验证 16,384 像素边界、警告开关及输出文件一致性。 |
| [Modular Avatar #2287](https://github.com/bdunderscore/modular-avatar/pull/2287) | 修复 Reactive Components 生成的 Unity 动画状态机名称警告，保留动画绑定；真实 Unity 回归测试及负对照通过。 |
| [ONNX #9178](https://github.com/onnx/onnx/pull/9178) | 补齐 ReduceSum 在 Opset 11 / 13 中对负轴、空轴与动态维度的形状推断回归测试。 |
| [Pinch #1](https://github.com/Chinglem/Pinch/pull/1) | 防止源码重建覆盖宿主配置，新增回归测试。 |
| [Floe #1144](https://github.com/jannskiee/floe/pull/1144) | 修复切换服务器地址后显示旧连接测试结果的问题。 |
| [e2e #3287](https://github.com/e2e-inc/e2e/pull/3287) | 更新简体中文文档中的 PR 测试产物与报告说明。 |

**已提交，尚未合并 · 18 open upstream pull requests**

| 领域 | 项目与改动 |
| --- | --- |
| XR / Unity | [OpenXR #626](https://github.com/KhronosGroup/OpenXR-SDK-Source/pull/626) Loader 无异常编译；[OpenXR #628](https://github.com/KhronosGroup/OpenXR-SDK-Source/pull/628) 为 Azure 的 Windows 构建矩阵和源码归档构建固定 VS 2022 镜像；[UniVRM #2855](https://github.com/vrm-c/UniVRM/pull/2855) 弹簧骨骼缓冲区修复；[vrc-get #3515](https://github.com/vrc-get/vrc-get/pull/3515) 锁定包候选仓库查询；[lilToon #448](https://github.com/lilxyzw/lilToon/pull/448) Avatar 预处理动画片段去重；[AvatarOptimizer #1846](https://github.com/anatawa12/AvatarOptimizer/pull/1846) Material Contacts 网格合并优化。 |
| 图形与资产 | [SPIRV-Tools #7113](https://github.com/KhronosGroup/SPIRV-Tools/pull/7113) 保留跨阶段 shader payload 成员；[SPIRV-Cross #2814](https://github.com/KhronosGroup/SPIRV-Cross/pull/2814) 指令结果名称关键字冲突；[DXC #9243](https://github.com/microsoft/DirectXShaderCompiler/pull/9243) FP16 fwidth SPIR-V 修复；[glTF Validator #261](https://github.com/KhronosGroup/glTF-Validator/pull/261) CLI 退出码；[KTX #1342](https://github.com/KhronosGroup/KTX-Software/pull/1342) 超大纹理提示；[KTX #1346](https://github.com/KhronosGroup/KTX-Software/pull/1346) 调试宏泄漏导致的 Windows 链接修复；[Assimp #7230](https://github.com/assimp/assimp/pull/7230) 3DS 拓扑法线平滑选项；[trimesh #2809](https://github.com/mikedh/trimesh/pull/2809) glTF 图元加载。 |
| AI / 开发工具 | [ONNX Runtime #34955](https://github.com/microsoft/onnxruntime/pull/34955) CPU 有符号整数除法溢出修复；[spaCy #14118](https://github.com/explosion/spaCy/pull/14118) Doc.tensor hook；[Jupyter Client #1184](https://github.com/jupyter/jupyter_client/pull/1184) ZeroMQ I/O 线程配置；[Winit #4947](https://github.com/rust-windowing/winit/pull/4947) Wayland 客户端装饰按钮配置。 |

<sub>状态更新于 2027-01-01。已通过评审但尚未合并的 PR 仍列在开放列表中；测试范围与限制见各 PR。</sub>

## 技术实验 · Engineering & research

- **[DSH Reliability Lab](https://github.com/Pasukalu/dsh-reliability-lab)**：故意让智能体中断，检查它能不能恢复、有没有重复执行操作；支持故障注入和可复现的离线测试。
- **[Center Domination Spectrum](https://github.com/Pasukalu/center-domination-spectrum)**：枚举小图、寻找反例，用 Lean 4 检查证明。

---

<p align="center"><sub>PICO · Unity · UdonSharp · Kotlin · Rust · Python · Lean 4</sub></p>
