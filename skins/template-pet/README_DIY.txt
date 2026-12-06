Capsule Reminder 桌宠皮肤 DIY 替换说明
=======================================

1. 替换自己的角色立绘（透明背景 PNG / WebP / GIF 均可）：
   - assets/pet_idle.png     贴边待机立绘（必填，建议面向左侧，贴左边缘时会自动镜像翻转）
   - assets/pet_hover.png    鼠标悬停时的互动立绘（可选）
   - assets/pet_drag.png     按住拖动时的立绘（可选）
   - assets/pet_alert.png    提醒到期弹窗时的立绘（可选）
   - assets/pet_suggest.png  收到无感建议时的立绘（可选）

2. 替换自己的语音 / 克隆语音提示音（支持 .wav / .mp3 / .ogg / .m4a）：
   - assets/sound_notify.wav   提醒到期时播放（可替换为你的克隆语音提醒）
   - assets/sound_suggest.wav  弹出建议卡片时播放
   - assets/sound_launch.wav   自动执行任务完成时播放
   （若改成了 .mp3 文件，记得同步修改 manifest.json 里对应的文件名！）

3. 调整大小与触发方式（修改 manifest.json 中的 layout）：
   - idle_width / idle_height：待机桌宠宽高（建议 80~140，范围 48~220 / 48~240）
   - pet_trigger："click"（点击展开，防误触）或 "hover"（悬停展开）
   - pet_flip_on_left：true（贴靠屏幕左侧时自动水平翻转朝向）

4. 修改 manifest.json 中的 id（如改成 my-pet，仅英文/数字/短横线）与 name，
   然后将整个文件夹压缩为 .zip，在 Capsule Reminder「设置 -> 皮肤管理 -> 导入皮肤包 (.zip)」一键导入即可！
