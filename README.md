<h1 align="center">帕苏卡露 · Pasukalu</h1>

<p align="center">
  <b>我做可以走进去的故事。</b><br>
  XR storytelling · PICO / VRChat · Open-source development
</p>

<p align="center">
  <a href="https://x.com/Pasukalu0">X / @Pasukalu0</a> ·
  <a href="mailto:mrpascalpa@icloud.com">邮件联系</a>
</p>

在 North Window Studio 做 PICO 混合现实游戏，也用 Unity 和 UdonSharp 创作 VRChat 世界。除了游戏开发，我还关注智能体可靠性、图形工具和 Lean 4。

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

## 开源贡献 · Open-source contributions

**已合并 · Merged**

| 项目 | 贡献 |
| --- | --- |
| [Pinch #1](https://github.com/Chinglem/Pinch/pull/1) | 防止源码重建覆盖宿主配置，新增重建保留与显式重置回归测试。 |
| [Floe #1144](https://github.com/jannskiee/floe/pull/1144) | 修复切换服务器地址后显示旧连接测试结果的问题。 |
| [e2e #3287](https://github.com/e2e-inc/e2e/pull/3287) | 更新简体中文文档中的 PR 测试产物与报告说明。 |

**已提交，待审核 · Open pull requests**

| 项目 | 贡献 |
| --- | --- |
| [Khronos OpenXR SDK #626](https://github.com/KhronosGroup/OpenXR-SDK-Source/pull/626) | 修复禁用异常处理时的 Loader 编译问题。 |
| [Khronos glTF Validator #261](https://github.com/KhronosGroup/glTF-Validator/pull/261) | 修复 CLI 无法处理资源时错误返回成功状态的问题。 |
| [Khronos KTX-Software #1342](https://github.com/KhronosGroup/KTX-Software/pull/1342) | 为超大纹理增加可移植性提示，不改变输出内容。 |
| [vrc-get #3515](https://github.com/vrc-get/vrc-get/pull/3515) | 为 VRChat 项目的锁定依赖增加候选仓库查询。 |
| [Khronos glTF-Blender-IO #2833](https://github.com/KhronosGroup/glTF-Blender-IO/pull/2833) | 静态网格导入时避免创建不必要的临时对象。 |
| [UniVRM #2855](https://github.com/vrm-c/UniVRM/pull/2855) | 防止弹簧骨骼缓冲区释放后重新分配备份数组，并保持后续缓冲区偏移正确。 |
| [ONNX #9178](https://github.com/onnx/onnx/pull/9178) | 补充 ReduceSum 在旧、新算子版本及空／省略轴输入下的形状推断回归测试。 |

## 技术实验 · Engineering & research

- **[DSH Reliability Lab](https://github.com/Pasukalu/dsh-reliability-lab)**：故意让智能体中断，检查它能不能恢复、有没有重复执行操作；支持故障注入和可复现的离线测试。
- **[Center Domination Spectrum](https://github.com/Pasukalu/center-domination-spectrum)**：枚举小图、寻找反例，用 Lean 4 检查证明。

---

<p align="center"><sub>PICO · Unity · UdonSharp · Kotlin · Rust · Python · Lean 4</sub></p>
