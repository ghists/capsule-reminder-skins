# Capsule Reminder 外部桌宠与主题皮肤仓库

本仓库为 [Capsule Reminder](https://github.com/ghists/capsule-reminder)（`v1.1.0+`）提供**可选外挂桌宠皮肤包**与 **DIY 制作模板**。  
所有皮肤均为**独立下载、按需安装**，不打包进主程序可执行文件，保持主程序极致轻量化。

![星夜猫娘 5 姿态预览](./docs/star-neko-preview.png)

---

## 一键安装方式（任选其一）

### 方式 A：复制链接在软件内直接安装（最简单）
1. 打开 **Capsule Reminder → 设置 → 皮肤管理**；
2. 复制下方任意皮肤包的 `.zip` 下载链接，粘贴到 **「从 GitHub / HTTPS 链接一键安装皮肤包」** 输入框；
3. 点击 **「下载并安装」** 即可自动校验、解压并立即切换生效！

- **星夜猫娘原创桌宠 (`star-neko`)**：
  ```text
  https://github.com/ghists/capsule-reminder-skins/releases/download/v1.0.0/star-neko-pet-skin-v1.0.0.zip
  ```
- **自定义桌宠 DIY 模板 (`template-pet`)**：
  ```text
  https://github.com/ghists/capsule-reminder-skins/releases/download/v1.0.0/template-pet-skin-v1.0.0.zip
  ```

### 方式 B：手动下载 `.zip` 本地导入
1. 前往本仓库右侧 [Releases](https://github.com/ghists/capsule-reminder-skins/releases) 下载 `.zip` 皮肤包；
2. 打开 **Capsule Reminder → 设置 → 皮肤管理 → 「导入皮肤包 (.zip)」** 选择压缩包即可。

> **随时切换与卸载**：在皮肤管理页可随时切回内置极简侧边条（`default`）或一键点击 **「卸载」** 移除外部皮肤。

---

## 内置收录皮肤包

| 皮肤 ID | 名称 | 类型 | 特性 |
| --- | --- | --- | --- |
| `star-neko` | 星夜猫娘 (Star Neko) | 桌宠皮肤 | 5 套独立姿态（待机 / 悬停招手 / 建议灵光 / 到点闹钟 / 拎起拖动）+ 3 首星铃提示音 + 暗紫星夜主题 |
| `template-pet` | 自定义桌宠模板 (DIY) | 桌宠模板 | 极简骨架结构，附中文替换说明，30 秒换上自己的立绘和克隆语音 |

---

## 如何做成你自己的专属角色与语音桌宠？

1. 下载并安装 `template-pet-skin-v1.0.0.zip`（或克隆本仓库复制 `skins/template-pet/` 文件夹）；
2. 在软件设置页点击 **「打开皮肤目录」** 进入对应皮肤文件夹；
3. **替换立绘**：用透明背景的 `.png` / `.webp` / `.gif` 替换 `assets/` 下的文件：
   - `pet_idle.png`：贴边待机立绘（必填，建议面向屏幕内侧，贴靠左侧时自动水平翻转）
   - `pet_hover.png`：鼠标悬停时的互动立绘（可选）
   - `pet_drag.png`：按住拖动时的立绘（可选）
   - `pet_alert.png`：提醒到期时的立绘（可选，也会同步展示在到期提醒卡片顶部）
   - `pet_suggest.png`：收到无感建议时的立绘（可选）
4. **替换提示音 / 克隆语音**：将自己录制或 AI 语音克隆生成的 `.wav` / `.mp3` / `.ogg` 放入 `assets/`，覆盖或修改 `manifest.json` 中的 `sound_notify`（到点提醒）、`sound_suggest`（无感建议）、`sound_launch`（自动执行反馈）；
5. **自定义尺寸与触发方式**：编辑 `manifest.json` 里的 `layout` 字段：
   ```json
   "layout": {
     "idle_mode": "pet",
     "idle_width": 100,
     "idle_height": 116,
     "pet_trigger": "click",
     "pet_flip_on_left": true
   }
   ```
   - `pet_trigger`: `"click"`（点击桌宠展开胶囊，防日常误触）或 `"hover"`（鼠标悬停自动展开）。
   - `idle_width` / `idle_height`: 桌宠待机逻辑尺寸（支持 `48~220` × `48~240` px，随系统缩放比例自适应）。
6. 改好后可直接在「皮肤管理」重新点击「应用此皮肤」热重载，也可以重新打包成 `.zip` 分享给朋友！
