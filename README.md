# Capsule Reminder 外部桌宠与主题皮肤仓库

本仓库为 [Capsule Reminder](https://github.com/ghists/capsule-reminder)（`v1.1.0+`）提供**可选外挂桌宠皮肤包**与 **KuroCat 兼容骨骼 DIY 模板**。  
所有皮肤均**独立下载、按需安装**，不打包进主程序可执行文件，保持主程序极致轻量化。

![星夜猫娘 5 姿态预览](./docs/star-neko-preview.png)

---

## 一键安装方式（任选其一）

### 方式 A：复制链接在软件内直接安装（最简单）
1. 打开 **Capsule Reminder → 设置 → 皮肤管理**；
2. 复制下方任意皮肤包的 `.zip` 下载链接，粘贴到 **「从 GitHub / HTTPS 链接一键安装皮肤包」** 输入框；
3. 点击 **「下载并安装」** 即可自动校验、解压并立即切换生效！

- **星夜猫娘原创桌宠 (`star-neko` v1.1.0，无方框发光 + 自由拖放)**：
  ```text
  https://github.com/ghists/capsule-reminder-skins/releases/download/v1.1.0/star-neko-pet-skin-v1.1.0.zip
  ```
- **KuroCat 兼容分层骨骼桌宠 DIY 模板 (`template-pet` v1.1.0)**：
  ```text
  https://github.com/ghists/capsule-reminder-skins/releases/download/v1.1.0/template-pet-skin-v1.1.0.zip
  ```

### 方式 B：手动下载 `.zip` 本地导入
1. 前往本仓库右侧 [Releases](https://github.com/ghists/capsule-reminder-skins/releases) 下载 `.zip` 皮肤包；
2. 打开 **Capsule Reminder → 设置 → 皮肤管理 → 「导入皮肤包 (.zip)」** 选择压缩包即可。

---

## 支持两种外挂桌宠协议（Capsule Reminder `v1.1.0+`）

| 皮肤 ID | 名称 | 模式 | 核心特性 |
| --- | --- | --- | --- |
| `star-neko` | 星夜猫娘 (Star Neko) | 多姿态精灵 | 5 套透明立绘 + 3 首星铃提示音 + 暗紫星夜主题，无方框发光、支持右键快捷菜单、自由拖放与靠边吸附 |
| `template-pet` | 骨骼桌宠 DIY 模板 | `layers.json` 分层骨骼 | **直接兼容 KuroCat 的 `layers.json` 骨骼规范**：65% 立体机械键盘与小白鼠、打字飘出立体键帽气泡、眼神跟随全局鼠标、自然眨眼、尾巴/呆毛/侧马尾/耳坠物理摆动、摸头弯弯笑眼+腮红+飘爱心、左右小猫爪精准拍键/握鼠标 |

---

## 如何导入你自己的 KuroCat 风格分层骨骼（`layers.json`）与克隆语音？

1. 安装 `template-pet-skin-v1.1.0.zip`，点击设置页 **「打开皮肤目录」** 进入皮肤文件夹；
2. 把你的 `layers.json` 与 `layers/*.png` 直接复制到 `rig/` 目录下；
3. 将自己录制或 AI 语音克隆生成的 `.wav` / `.mp3` / `.ogg` 放入 `assets/`，并在 `manifest.json` 中指向 `sound_notify` / `sound_suggest` / `sound_launch`；
4. 在 `manifest.json` 中微调 `layout.idle_width` / `idle_height`（支持 `48~300` × `48~320`）与 `pet_free_drag: true`（拖近左右边缘 28px 自动吸附，其余位置自由停靠）；
5. 回到设置页重新应用该皮肤，或打包为 `.zip` 备份与分享！

---

## 致谢与开源参考

分层骨骼清单规范（`layers.json`）、立体 65% 机械键盘与小白鼠舞台、打字飘出按键气泡及右键互动设计深受优秀开源项目 **[KuroCat](https://github.com/qianyiai/KuroCat)**（MIT License，`https://kurocat.org/`）的启发与参考，特此向 KuroCat 作者及社区贡献者致谢！
