Capsule Reminder 桌宠皮肤 DIY 说明（v1.2.0+ 支持双模式）
========================================================

【模式 A：兼容 KuroCat 的分层骨骼活体桌宠（推荐）】
直接将 KuroCat 风格的 layers.json 与 layers/*.png 放进本皮肤的 rig/ 目录即可！
- 自动支持：眼神实时跟随全局鼠标、自然眨眼、尾巴/呆毛/侧马尾/耳坠物理摆动、猫耳微抖、摸头弯弯笑眼+腮红+飘爱心、敲键盘/点鼠标小猫爪联动、久置打盹。
- 支持桌面自由拖放（拖近左右屏幕边缘 28px 内自动贴边吸附，放在桌面其他角落则原地停靠）。
- 若要调整尺寸，改 manifest.json 里的 layout.idle_width / idle_height（建议 140~220）。

【模式 B：简易单图多姿态桌宠】
删除 manifest.json 里的 "pet_rig" 字段，直接替换 assets/pet_idle.png、pet_hover.png、pet_drag.png、pet_alert.png、pet_suggest.png 即可。

【替换自定义语音 / 克隆语音】
将 .wav / .mp3 / .ogg / .m4a 放入 assets/ 并修改 manifest.json 中的 sound_notify / sound_suggest / sound_launch 即可。
