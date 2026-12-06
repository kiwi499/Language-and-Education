# Google Flow 开头 40 秒：按完整台词分镜（替换原稿 01–05）

> **已被新版替代：** 用户要求将一位说话者的完整独白尽量一次生成，不能把独白拆成四条。请使用 [`google_flow_production_plan_v2.md`](google_flow_production_plan_v2.md)。

这份修订覆盖 `google_flow_production_plan.md` 的镜头 **01–05**；从原稿 **06｜00:40** 起继续执行。镜头 05 的独立停顿镜头不再需要。生成只需短片相接，不要求 Flow 一次完成整段；每条视频只安排一位说话人、一句完整的原稿台词（镜头 04 为实际在场的双人对话，按顺序两人各一句）。**仅粘贴下方对应镜头的英文引用段落到 Flow**，时码和操作说明不粘贴。

| 镜头 | 时间预算 | 设置 | 说话内容 |
| --- | --- | --- | --- |
| 01 | 00:00–00:08 | Omni Flash 1.2 / 8s / Ingredients | Guest 录音第一句 |
| 02 | 00:08–00:15 | Omni Flash 1.2 / 7s / Ingredients | Guest 录音第二句 |
| 03 | 00:15–00:23 | Omni Flash 1.2 / 8s / Ingredients | Guest 录音第三句 |
| 03B | 00:23–00:30 | Omni Flash 1.2 / 7s / Ingredients | Guest 录音第四句 |
| 04 | 00:30–00:40 | Omni Flash 1.2 / 10s / Ingredients | Assistant、Producer 各一句 |

开头四条只加入 `@Studio`、必要的 `@Producer`/`@Assistant`，**始终不加入 Guest 的照片、Character、头像或人像素材**。若账号里已经建了 Guest 的 AI voice，可在 Ingredients 中仅添加同一声线的 **Voice**，不要添加她的视觉 Character；若 Voice 无法单独用于这种任务，先靠文字指导生成，并以同一 AI 音色后期补救。所有录音镜头均用设备、背影、过肩或听者侧后方构图，**不显示任何人的嘴在发声**，避免模型把录音台词交给 Assistant。尽管如此，模型仍可能出错：听见错词/错人声时先检查画面是否可用，不靠反复加“必须”承诺百分百解决。

### 01｜00:00–00:08｜录音第一句

选择：`@Studio`、`@Producer`、`@Assistant`；**无 Guest 视觉参考**。如果刚生成的版本画面好，只是末尾静默 2 秒且错误说话人的嘴没有入镜，可以先保留画面，裁掉静默，把音频后期换掉；如果 Assistant 明显在对口型，建议重做这一条。

> Photorealistic modest contemporary UK radio studio. Use @Studio for the unchanged layout with the corridor door closed and the red recording light off. @Assistant presses play at the desk while @Producer sits beside her. Show an eye-level wide view for the room, then the playback button and the listeners from behind or over the shoulder; do not show anyone's moving mouth. Exactly ONE audio line is heard, as a PRE-RECORDED female voice coming only from the studio monitor speakers, not from either person in the room. This unseen woman speaks clear, natural modern southern British English and says exactly: “On summer mornings, Mum opened the tall windows before breakfast.” Neither @Assistant nor @Producer speaks. End immediately after the recorded sentence, with no added words, reply or extended silent reaction. The recorded speaker is never seen, pictured, reflected or represented. No house or garden footage, music or subtitles.

### 02｜00:08–00:15｜录音第二句

选择：`@Studio`、`@Producer`、`@Assistant`；无 Guest 视觉参考。画面可以只拍控制台、波形和两人的背影。

> Continue in exactly the same UK radio studio with the door closed and the red recording light off. Show only the audio desk, playback waveform and the two listeners from behind; no visible talking mouths. The SAME unseen female voice continues as a PRE-RECORDED playback from the studio monitor speakers, in the same natural modern southern British English. Exactly ONE audio line, with no other speech: “Beyond the gravel drive, the garden ran down to a little pond.” @Assistant and @Producer do not speak. End as the sentence finishes. No image of the speaker, house, garden or pond; no subtitles or music.

### 03｜00:15–00:23｜录音第三句

选择：`@Studio`、`@Producer`、`@Assistant`；无 Guest 视觉参考。

> Same studio and established lighting. In a calm close view of the computer editor and a restrained over-the-shoulder view of the listening producer and assistant, neither person's mouth is visible. The SAME unseen female recording, heard only through the monitor speakers, speaks exactly ONE complete sentence in the SAME natural modern southern British English voice: “She'd be among the roses, sleeves rolled up, calling me in before the tea got cold.” No dialogue from @Producer or @Assistant. End promptly on completion of the recorded sentence. Never visualize the woman or the memory; no music or subtitles.

### 03B｜00:23–00:30｜录音第四句

选择：`@Studio`、`@Producer`、`@Assistant`；无 Guest 视觉参考。

> Same radio studio. Simple playback equipment detail and listening reactions seen only from behind or in a profile that does not show speech; the door stays closed and recording light off. The SAME unseen woman's PRE-RECORDED voice through the speakers says exactly ONE complete final sentence in natural modern southern British English: “Whenever I smell wet grass, I can hear her voice again.” @Assistant and @Producer remain silent and close their mouths. After the sentence ends, @Assistant turns toward @Producer to begin the next shot. Do not show or hint at the recorded speaker's appearance, and do not add other dialogue, subtitles or music.

### 04｜00:30–00:40｜在场人物回应

选择：`@Studio`、`@Producer`、`@Assistant`；无 Guest 视觉参考。此时才给 Assistant 和 Producer 看得清脸的对话镜头。

> The playback has finished. In the same modest UK radio studio, show @Assistant and @Producer in a natural eye-level two-shot. @Assistant, visibly speaking in natural conversational British English, says exactly: “I can almost see that garden.” She then closes her mouth and listens. @Producer, visibly speaking in natural conversational British English, replies exactly: “That’s a beautiful opening for The Days We Remember. Invite her to the studio.” He then falls silent. No additional dialogue, no voice from the recorded guest, and no opening title or subtitles. The corridor door remains closed and the red recording light is off. End with the two at the desk; the unseen guest is still not pictured.

## 剪辑提醒

- 单条镜头生成完若台词说完还多出 1–2 秒静默，可在 Scenebuilder 拖动片段末尾把静默裁去；下一个镜头在这句完成后接入。**实际声音语速优先于表中时码**，之后用其他镜头停顿调整总片长。
- 先听镜头 01 的准确十几个词能否完整说出，并检查 Assistant 有没有张嘴；再决定要不要继续生成 02–03B。录音镜头中的角色口型不能靠换声音自动修复，所以避开可见嘴部比单纯强调“她不说话”可靠。
- 镜头 04 由两位在场角色说话，与前四条纯录音镜头不同；若这段 10 秒内两句说不完，可拆成两个各只有一人的短片段，再裁切合并。
- Google Flow 的原生声线在四个生成片段中可能飘移，完全相同的声音并不由这些提示词保证。若角色归属或口音仍不对，保留合适画面，静音原声，另用同一个 AI 音色生成 Guest 的完整录音覆盖镜头 01–03B；镜头 09 直接复用开头的录音片段。
